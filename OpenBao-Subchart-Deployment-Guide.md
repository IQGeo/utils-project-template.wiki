# OpenBao Subchart Deployment Guide

This guide covers deploying **OpenBao bundled with the IQGeo platform** as a
Helm subchart — a single `helm install` puts the vault, its bootstrap, the
add-tenant hook, and the IQGeo app together in one namespace.

If instead you want a **standalone OpenBao cluster** serving many IQGeo tenants
in other namespaces, use the [standalone examples](https://github.com/IQGeo/utils-helm-iqgeo-openbao/tree/main/examples)
in `utils-helm-iqgeo-openbao`:

- [dev.yaml](https://github.com/IQGeo/utils-helm-iqgeo-openbao/blob/main/examples/dev.yaml) — dev mode, HTTP, auto-init
- [production-awskms.yaml](https://github.com/IQGeo/utils-helm-iqgeo-openbao/blob/main/examples/production-awskms.yaml) — HA raft + TLS + AWS KMS auto-unseal

The subchart flow layers IQGeo on top of the same wrapper chart.

---

## Contents

- [⚠ Operational safety — READ BEFORE PROD](#-operational-safety--read-before-prod)
- [When to use subchart mode](#when-to-use-subchart-mode)
- [The three subchart variants](#the-three-subchart-variants)
- [Prerequisites (all variants)](#prerequisites-all-variants)
- [Variant 1: Dev subchart](#variant-1-dev-subchart)
- [Variant 2: Production subchart with AWS KMS auto-unseal](#variant-2-production-subchart-with-aws-kms-auto-unseal)
- [Variant 3: Production subchart with Shamir + Kubernetes Secret auto-unseal](#variant-3-production-subchart-with-shamir--kubernetes-secret-auto-unseal)
- [How bootstrap and add-tenant fit together](#how-bootstrap-and-add-tenant-fit-together)
- [Secret contents reference](#secret-contents-reference)
- [Troubleshooting](#troubleshooting)

---

## ⚠ Operational safety — READ BEFORE PROD

The bootstrap job creates Secret `openbao-keys` containing the only copies
of:

- **Recovery keys** (AWS KMS variant) — required to run
  `operator generate-root` if the tenant-admin token is lost. Without them
  you cannot mint a new admin token and **the vault's data becomes
  permanently inaccessible** even though KMS can still unseal it.
- **Shamir unseal keys** (Shamir variant) — required to unseal the vault on
  every pod restart. If the Secret is lost, the vault stays sealed forever
  and all stored secrets are **unrecoverable**.
- **Root token** — revoked after first install but regenerable with the
  recovery/unseal keys; useless without them.

### 1. Back up `openbao-keys` OUT OF BAND, IMMEDIATELY after first install

Run this once, right after the first successful deploy, and store the
output in a password manager, break-glass vault, or offline encrypted media
— **not** in git, **not** in the same Kubernetes cluster.

```bash
NS=my-ns
kubectl -n "$NS" get secret openbao-keys -o json \
  | jq '{
      cluster: env.CLUSTER,
      namespace: "'"$NS"'",
      captured_at: now | todate,
      data: (.data
        | with_entries(.value = (.value | @base64d))
        | with_entries(select(.key | test("keys_b64|root_token|seal_mode"))))
    }' \
  > "openbao-recovery-${NS}-$(date +%Y%m%d).json"
```

Re-run this after any rekey or reinit. Test the backup by running a dry
`operator generate-root` in a non-prod cluster — a backup you haven't
verified is not a backup.

### 2. Do NOT delete these without a recovery plan

| Resource | Effect if deleted |
|---|---|
| Secret `openbao-keys` | No way to mint new admin token (KMS) or unseal (Shamir). All secrets lost. |
| PVC `data-<release>-0` (raft storage) | Vault data gone. All secrets lost. Recovery keys won't help. |
| Secret `openbao-server-tls` / auto-generated TLS | Vault unreachable until a new cert with matching SANs is issued; existing raft data survives. |
| The AWS KMS key (KMS variant) | Vault can never be unsealed again. **There is no recovery path.** Set `DeletionProtection` and a long pending-deletion window. |

The `destroy-all` target in the reference Makefile will delete all of the
above. Only run it against test clusters.

### 3. Seal mode is effectively immutable

Switching seal modes (e.g. KMS → Shamir) on a running vault requires a
`seal migrate` with the old unseal material present. You cannot
"re-deploy with different values" to change seal mode — that gives you an
uninitialized vault that refuses to start against existing raft data.
Pick the seal mode once per cluster lifetime.

### 4. HA replica count in the reference values is 1

The values files in `deploys/iqgeo-openbao-subchart-{prod,prod-shamir}/`
set `replicas: 1` for test-cluster convenience. For real production:

- Set `openbao-server.openbao.server.ha.replicas: 3` (raft needs an odd
  quorum; 3 tolerates 1 failure, 5 tolerates 2).
- Ensure `dataStorage.storageClass` is a real block storage class with
  per-pod volumes (EBS gp3, not EFS — raft does not tolerate shared FS).
- Spread pods across AZs via pod anti-affinity or topology spread
  constraints (add to `openbao-server.openbao.server.extraLabels` and a
  matching `topologySpreadConstraints`).

### 5. Audit logging is not enabled by default

Enable a file audit device so tenant-token misuse is traceable. Add to the
post-install workflow (requires tenant-admin token):

```bash
TENANT_TOKEN=$(kubectl -n my-ns get secret openbao-keys \
  -o jsonpath='{.data.tenant_admin_token}' | base64 -d)

kubectl -n my-ns exec -it my-release-0 -- \
  bao audit enable file file_path=/openbao/audit/audit.log
```

This requires the server pod to have a writable audit volume mount — add
one to `openbao-server.openbao.server.volumes` / `volumeMounts` before
enabling.

### 6. Ingress / external exposure

None of the reference values expose OpenBao outside the cluster. Leave it
that way. The app pods reach the vault via `<release>.<namespace>.svc`.
If you need admin access from outside, use `kubectl port-forward`, not an
Ingress.

---

## When to use subchart mode

Subchart mode is appropriate when:

- Each deploy gets its own vault — test clusters, per-customer single-tenant
  installs, ephemeral environments.
- You want the entire stack to lifecycle as one Helm release (single
  `install`, `upgrade`, `uninstall`).
- You don't need many IQGeo tenants to share a single vault.

Use **standalone** mode when one OpenBao cluster serves multiple IQGeo tenant
namespaces, each with its own OpenBao *namespace* for secret isolation.

---

## The three subchart variants

| Variant | TLS | Seal | Sidecar injection | Use case |
|---|---|---|---|---|
| Dev | no (HTTP) | auto-init, root `myroot` | env vars (`OPENBAO_TOKEN` / `OPENBAO_ADDRESS`) | Local dev, minikube, CI smoke tests |
| Prod — AWS KMS | yes | AWS KMS auto-unseal | agent-injector sidecar | EKS production — strongest seal |
| Prod — Shamir | yes | Shamir + Kubernetes Secret auto-unseal | agent-injector sidecar | Test clusters / on-prem without cloud KMS |

All three share:
- The same wrapper chart (`utils-helm-iqgeo-openbao`) as the OpenBao
  dependency, aliased `openbao-server`.
- The same add-tenant hook (`openbao-add-tenant-job.yaml` in the IQGeo chart)
  that creates the per-release OpenBao namespace, k8s auth role, and policy.
- The same tenant-admin token handoff via Secret `openbao-keys`.

---

## Prerequisites (all variants)

- `helm ≥ 3.12`, `kubectl` configured against the target cluster
- The IQGeo platform chart (`cloud-helm-iqgeo-platform`) checked out locally
- The wrapper chart (`utils-helm-iqgeo-openbao`) checked out locally (fetched
  automatically by `helm dependency update`)
- A reachable Postgres and a registry pull secret (`container-registry`) —
  same as any IQGeo deploy
- For production variants: cluster `StorageClass` for the raft volume
  (`storageClass: efs`, `gp3`, etc.) and a DNS zone for ingress
- For the **AWS KMS** variant only: an AWS KMS key + IAM role with IRSA

The three working reference implementations live in
`deploys/iqgeo-openbao-subchart-{dev,prod,prod-shamir}/` in the
`devops-WFM-43-dependencies-development` repo.

---

## Variant 1: Dev subchart

**What you get.** Single replica, HTTP, in-memory storage, root token
`myroot`. No bootstrap job, no TLS, no KMS, no sidecar injector. The
platform pod receives `OPENBAO_TOKEN` and `OPENBAO_ADDRESS` as plain env
vars so it can talk to the vault directly.

**values.yaml sketch:**

```yaml
openbao-server:
  enabled: true
  devMode: true
  openbao:
    global:
      tlsDisable: true
    server:
      dev:
        enabled: true
        devRootToken: "myroot"
      ha:
        enabled: false
      standalone:
        enabled: true
      volumes: null
      volumeMounts: null
      dataStorage:
        enabled: false
    injector:
      enabled: true
```

**Deploy (in the `cloud-helm-iqgeo-platform` chart directory):**

```bash
helm dependency update .
helm upgrade --install iqgeo . \
  --namespace my-dev --create-namespace \
  -f values.yaml \
  --set "extraPodEnv[0].name=OPENBAO_TOKEN" \
  --set-string "extraPodEnv[0].value=myroot" \
  --set "extraPodEnv[1].name=OPENBAO_ADDRESS" \
  --set-string "extraPodEnv[1].value=http://iqgeo.my-dev.svc:8200"
```

**Verify.** `kubectl -n my-dev get pods` → all pods `1/1 Running`.

**Do not use this variant for anything persistent.** Dev mode wipes the
vault on pod restart.

---

## Variant 2: Production subchart with AWS KMS auto-unseal

**What you get.** HA raft with persistent storage, HTTPS listener, AWS KMS
as the seal backend (vault stays unsealed across restarts without any
Kubernetes-side action), bootstrap hook that stores only **recovery keys**
(which cannot unseal — only used for rekey/generate-root), agent-injector
sidecar, and tenant-admin token in Secret `openbao-keys`.

**Security property.** Compromise of Secret `openbao-keys` does **not**
grant the ability to unseal the vault. Only AWS IAM principals with
`kms:Decrypt` on the configured key can unseal.

**Prerequisites specific to this variant:**

1. AWS KMS symmetric key (ENCRYPT_DECRYPT):
   ```bash
   aws kms create-key --description "OpenBao auto-unseal" \
     --key-usage ENCRYPT_DECRYPT \
     --query KeyMetadata.Arn --output text
   ```
2. IAM role with `kms:Encrypt`, `kms:Decrypt`, `kms:DescribeKey`,
   `kms:GenerateDataKey` on that key, trusted by the OpenBao ServiceAccount
   via IRSA (EKS → OIDC provider → role trust policy with
   `sub = system:serviceaccount:<ns>:openbao`).
3. TLS material. The reference deploy auto-generates a self-signed CA and
   server cert. For production, provide your own cert-manager `Certificate`
   with SANs covering `<release>.<namespace>.svc` and
   `<release>-openbao-server.<namespace>.svc`.

**values.yaml sketch (see `deploys/iqgeo-openbao-subchart-prod/values.yaml`
for the full working version):**

```yaml
openbao-server:
  enabled: true
  devMode: false
  openbao:
    server:
      image:
        tag: "2.5.0"
      ha:
        enabled: true
        replicas: 1
        raft:
          enabled: true
          config: |
            listener "tcp" {
              address         = "[::]:8200"
              cluster_address = "[::]:8201"
              tls_cert_file   = "/openbao/tls/tls.crt"
              tls_key_file    = "/openbao/tls/tls.key"
            }
            storage "raft" {
              path = "/openbao/data"
            }
            service_registration "kubernetes" {}
            seal "awskms" {
              region     = "us-west-2"
              kms_key_id = "arn:aws:kms:us-west-2:ACCOUNT_ID:key/KEY_ID"
            }
            disable_mlock = true
      volumes:
        - name: tls
          secret:
            secretName: openbao-<release>-tls
      volumeMounts:
        - name: tls
          mountPath: /openbao/tls
          readOnly: true
      dataStorage:
        enabled: true
        size: 5Gi
        storageClass: efs

  openbao-bootstrap:
    enabled: true
    seal:
      mode: awskms
      autoUnseal:
        recoveryShares: 5
        recoveryThreshold: 3

openbao:
  enabled: true
  tlsSecret: "openbao-ca"
```

**Deploy.** The full orchestration (TLS generation, KMS key resolution,
helm args) is in `deploys/iqgeo-openbao-subchart-prod/deploy.sh`. Minimal
direct invocation:

```bash
helm dependency update ../cloud-helm-iqgeo-platform
helm upgrade --install my-release ../cloud-helm-iqgeo-platform \
  --namespace my-ns --create-namespace \
  -f values.yaml \
  --set "openbao-server.openbao-bootstrap.openbao.address=https://my-release.my-ns.svc:8200" \
  --set "openbao-server.openbao-bootstrap.openbao.caCertSecret=openbao-ca" \
  --set "openbao.tlsSecret=openbao-ca"
```

**Read the tenant admin token:**

```bash
kubectl -n my-ns get secret openbao-keys \
  -o jsonpath='{.data.tenant_admin_token}' | base64 -d
```

---

## Variant 3: Production subchart with Shamir + Kubernetes Secret auto-unseal

**What you get.** Same as Variant 2 (HA raft, TLS, persistent storage,
add-tenant hook, sidecar injector) but seal mode is Shamir and the 5
unseal keys live in Secret `openbao-keys` under key `unseal_keys_b64`. On
every pod restart the bootstrap job (post-upgrade hook) reads those keys
and POSTs them to `/v1/sys/unseal` until the vault is unsealed.

**⚠ Security trade-off.**

- Any principal with `get` on Secrets in the OpenBao namespace can unseal
  the vault. They can then log in with the stored root token (if not yet
  revoked) or use Vault API endpoints that require unseal-key quorum
  (rekey, generate-root, remove-peer).
- Compared to AWS KMS, the blast radius of a stolen Kubernetes Secret
  extends to vault unseal itself, not just whatever tokens are stored.
- Lock down Secret RBAC (separate SA for the bootstrap job, deny `get
  secrets/openbao-keys` to everyone else via RBAC) and audit Secret reads
  via the Kubernetes API audit log.

**When this is acceptable:**

- Test/CI clusters that never hold real customer data.
- On-prem clusters with no cloud KMS available, where operations accepts
  the trade-off for operational simplicity.
- Environments where the vault contents are lower-value than the operational
  cost of integrating a cloud KMS.

### How it works

**Server config.** The raft `config:` HCL **omits** the `seal "awskms"`
stanza entirely. With no seal stanza configured, OpenBao defaults to
Shamir. It therefore starts **sealed** on every pod boot.

**Bootstrap on first install:**
1. `POST /v1/sys/init` with `{secret_shares: 5, secret_threshold: 3}`
2. Receives 5 base64 unseal keys + root token
3. Loops `/v1/sys/unseal` until sealed = false
4. Writes `unseal_keys_b64`, `tenant_admin_token`, `seal_mode: shamir` into
   Secret `openbao-keys`
5. Revokes root token

**Bootstrap on pod restart (post-upgrade hook):**
1. Sees `/v1/sys/health` reports `sealed: true`
2. Reads `unseal_keys_b64` from Secret
3. Replays `/v1/sys/unseal` until unsealed

### Prerequisites specific to this variant

- Everything from Variant 2 **except** AWS KMS and the IAM role.
- You still need TLS. The reference deploy auto-generates self-signed.

### values.yaml sketch

(See `deploys/iqgeo-openbao-subchart-prod-shamir/values.yaml` for the full
working version.)

```yaml
openbao-server:
  enabled: true
  devMode: false
  openbao:
    server:
      image:
        tag: "2.5.0"
      ha:
        enabled: true
        replicas: 1
        raft:
          enabled: true
          # NOTE: no seal stanza — vault starts Shamir-sealed.
          config: |
            listener "tcp" {
              address         = "[::]:8200"
              cluster_address = "[::]:8201"
              tls_cert_file   = "/openbao/tls/tls.crt"
              tls_key_file    = "/openbao/tls/tls.key"
            }
            storage "raft" {
              path = "/openbao/data"
            }
            service_registration "kubernetes" {}
            disable_mlock = true
      volumes:
        - name: tls
          secret:
            secretName: openbao-<release>-tls
      volumeMounts:
        - name: tls
          mountPath: /openbao/tls
          readOnly: true
      dataStorage:
        enabled: true
        size: 5Gi
        storageClass: efs

  openbao-bootstrap:
    enabled: true
    seal:
      mode: shamir
      shamir:
        secretShares: 5
        secretThreshold: 3

openbao:
  enabled: true
  tlsSecret: "openbao-ca"
```

### Deploy

```bash
helm dependency update ../cloud-helm-iqgeo-platform
helm upgrade --install my-release ../cloud-helm-iqgeo-platform \
  --namespace my-ns --create-namespace \
  -f values.yaml \
  --set "openbao-server.openbao-bootstrap.openbao.address=https://my-release.my-ns.svc:8200" \
  --set "openbao-server.openbao-bootstrap.openbao.caCertSecret=openbao-ca" \
  --set "openbao.tlsSecret=openbao-ca"
```

### Expected behaviour on first install

The Shamir init + unseal happens inside the bootstrap job. While that runs,
the add-tenant hook may fire *before* the OpenBao namespace exists inside
the vault, causing the app pod to crash-loop once or twice with
`namespace not found`. Helm's hook weights (`bootstrap: 0`, `RBAC: 5`,
`add-tenant: 10`) sequence the Jobs, but the platform Deployment's
readiness depends on the Secret being populated, so a brief restart cycle
is normal. The pod self-recovers once `openbao-keys` is written.

### Verify

```bash
# Secret has Shamir-specific field
kubectl -n my-ns get secret openbao-keys -o json | jq '.data | keys'
# → ["seal_mode","tenant_admin_token","tenant_admin_username","unseal_keys_b64"]

# Seal mode recorded
kubectl -n my-ns get secret openbao-keys \
  -o jsonpath='{.data.seal_mode}' | base64 -d
# → shamir

# Force a pod restart to exercise the re-unseal path
kubectl -n my-ns delete pod my-release-0
# Watch bootstrap Job logs for "Unsealing with 5 stored keys..."
```

---

## How bootstrap and add-tenant fit together

Both are Helm **post-install / post-upgrade** Jobs. Weights:

| Hook | Weight | File |
|---|---|---|
| bootstrap | 0 | `openbao-bootstrap/templates/job.yaml` |
| RBAC for add-tenant | 5 | `openbao-add-tenant-rbac.yaml` (platform chart) |
| add-tenant | 10 | `openbao-add-tenant-job.yaml` (platform chart) |

The bootstrap job creates `openbao-keys` with the tenant-admin token. The
add-tenant job logs in with that token, creates the OpenBao namespace
named after the release namespace, mounts kv-v2, enables the k8s auth
method, writes a role bound to the platform ServiceAccount, and writes a
policy granting access to `secret/data/<app-path>/*`.

Once add-tenant completes, the agent-injector sidecar (in production
variants) can mint tokens via the k8s auth role and the platform reads
secrets through the injected sidecar. No plaintext credentials on disk.

---

## Secret contents reference

Secret `openbao-keys`, base64-encoded fields:

| Field | AWS KMS variant | Shamir variant |
|---|---|---|
| `root_token` | present on first install, revoked after tenant-admin is created | same |
| `tenant_admin_token` | valid userpass-issued token (use this for admin ops) | same |
| `tenant_admin_username` | userpass username used to mint the token | same |
| `recovery_keys_b64` | 5 base64 recovery keys (cannot unseal) | absent |
| `unseal_keys_b64` | absent | 5 base64 Shamir shares (can unseal) |
| `seal_mode` | `awskms` | `shamir` |

The field name difference is deliberate: a distinct key makes it obvious at
audit time whether the stored material grants unseal capability.

---

## Troubleshooting

**`FATAL: password authentication failed for user "..."` in the platform pod.**
Usually means `db-credentials` / `om-db-credentials` Secrets were recreated
with an empty username. In the reference deploy the Makefile sets
`DB_USERNAME ?= postgres` which flows into `deploys/common/common.sh
ensure_iqgeo_supporting_resources`. If you hand-recreate those Secrets
outside `make`, pass `username=postgres` explicitly.

**`namespace not found` errors from the add-tenant job (Shamir variant, first install).**
Expected — the bootstrap job hasn't finished the Shamir init+unseal yet.
The app pod will crash-loop once or twice and self-recover.

**`x509: certificate signed by unknown authority` from tenants reaching the vault.**
The `openbao-ca` Secret wasn't distributed to the tenant namespace. In
subchart mode it's created in-namespace. In standalone + tenant mode,
`deploys/iqgeo-tenant-prod/deploy.sh` calls
`distribute_openbao_ca_to_namespace` to copy it.

**X.509 `CommonName field too long` during self-signed cert generation.**
Fixed upstream in `deploys/common/common.sh`: the CN is now a short fixed
string (`/CN=openbao`) and real identity lives in SANs. If you see this
on an older branch, merge the fix.

**Releases stuck in `uninstalling` / `pending-upgrade`.**
Use `make destroy-all` (in the `devops-WFM-43-dependencies-development`
repo) which force-uninstalls `--no-hooks` and clears Helm state Secrets
and namespace finalizers.

---

## See also

- [Standalone OpenBao examples](https://github.com/IQGeo/utils-helm-iqgeo-openbao/tree/main/examples) — dev and AWS KMS production values files for a standalone deploy
- [`utils-helm-iqgeo-openbao` README](https://github.com/IQGeo/utils-helm-iqgeo-openbao/blob/main/README.md) — chart reference, values, upstream passthrough
- [`openbao-bootstrap` subchart](https://github.com/IQGeo/utils-helm-iqgeo-openbao/tree/main/charts/openbao-bootstrap) — init/unseal Job, seal-mode branching
- [Kubernetes Deployment Guide](Kubernetes-Deployment-Guide) — general IQGeo deployment workflow
