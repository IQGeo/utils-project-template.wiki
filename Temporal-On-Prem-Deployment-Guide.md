This guide covers deploying the **IQGeo Temporal stack on-prem** — Temporal
server, the tenant-controller, OpenBao, and one or more om-worker tenants all
running inside a **single Kubernetes cluster**. This is the recommended
topology for on-prem / single-cluster installations where all three trust
domains (Temporal, OpenBao, IQGeo platform) live together and communicate over
internal Kubernetes services — no public ingress, no cross-cluster JWT.

> **Structured like** the
> [OpenBao Standalone Deployment Guide](OpenBao-Standalone-Deployment-Guide).
> Where this guide deploys OpenBao on-prem it follows that guide's
> standalone/on-prem mode; read the two together when standing up a full
> on-prem stack.

The charts live in
[`utils-helm-iqgeo-temporal`](https://github.com/IQGeo/utils-helm-iqgeo-temporal)
(`charts/temporal`, `charts/temporal-tenant-controller`, `charts/temporal-om-worker`). The
authoritative cross-cluster production reference is
`devops-WFM-43-dependencies-development/deploys/xc-isolated/`; this guide is the
**on-prem (same-cluster)** counterpart of that reference.

---

## Contents

- [Architecture Overview](#architecture-overview)
- [When to use on-prem mode](#when-to-use-on-prem-mode)
- [Prerequisites](#prerequisites)
- [Step 1 — Deploy Temporal server](#step-1--deploy-temporal-server)
  - [Temporal values reference](#temporal-values-reference)
  - [Deploy command](#deploy-command)
- [Step 2 — Deploy the tenant-controller](#step-2--deploy-the-tenant-controller)
- [Step 3 — Create a tenant](#step-3--create-a-tenant)
- [Step 4 — Deploy om-worker](#step-4--deploy-om-worker)
- [Managing tenants](#managing-tenants)
  - [Adding a tenant](#adding-a-tenant)
  - [Removing a tenant](#removing-a-tenant)
- [Operational notes](#operational-notes)
- [Troubleshooting](#troubleshooting)

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│  Kubernetes Cluster (on-prem)                                   │
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  Namespace: temporal-system                               │  │
│  │    temporal-server (frontend/history/matching/worker)     │  │
│  │    temporal-web (UI)                                       │  │
│  │    temporal-admintools                                     │  │
│  │    Service: temporal-frontend.temporal-system.svc:7233    │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌───────────────────────────────┐  ┌──────────────────────┐    │
│  │ Namespace: tenant-controller- │  │ Namespace:           │    │
│  │            system             │  │   openbao-system     │    │
│  │   tenant-controller (operator)│  │  openbao-server (HA) │    │
│  │   watches Tenant CRs          │  │  vault-agent-injector│    │
│  └───────────────────────────────┘  └──────────────────────┘    │
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  Namespace: tenant-acme-dev                               │  │
│  │    om-worker  +  vault-agent sidecar (2/2)                │  │
│  │     → Temporal gRPC (in-cluster SA token, audience temporal)│ │
│  │     → OpenBao    (native kubernetes auth, in-cluster)     │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
       PostgreSQL (temporal, temporal_visibility, iqgeo_* databases)
```

**Key points:**

- All components run in **one cluster**; Temporal gRPC is reached over the
  internal `temporal-frontend.temporal-system.svc` service — there is no gRPC
  ingress and no cross-cluster JWT exchange.
- OpenBao uses **native `kubernetes` auth** (the om-worker's auto-mounted
  ServiceAccount token), not the cross-cluster JWT flow.
- The **tenant-controller** reconciles a `Tenant` CR into a Temporal namespace
  plus the OpenBao tenant namespace and policies.
- Temporal auth can be **disabled for dev** (`--allow-no-auth`); the
  claim-mapper server image is still used so the same config promotes cleanly
  to cross-cluster later.

---

## When to use on-prem mode

| Scenario | Recommended mode |
|----------|------------------|
| Single on-prem cluster, all trust domains co-located | **On-prem (same-cluster)** ✓ |
| Dev / CI / single-tenant evaluation | On-prem (single tenant) |
| Multiple cloud clusters / public clients / multi-tenant SaaS | Cross-cluster (see [Deployment Guide](https://github.com/IQGeo/utils-helm-iqgeo-temporal/blob/main/docs/DEPLOYMENT_GUIDE.md)) |

On-prem is appropriate when:

- You run a single cluster and want internal-service communication only.
- You do not need public gRPC/Web ingress or cross-cluster OIDC trust.
- OpenBao and Temporal share the cluster lifecycle and you authenticate with
  native Kubernetes ServiceAccount tokens.

---

## Prerequisites

| Requirement | Detail |
|-------------|--------|
| Kubernetes | v1.24+ |
| Helm | v3.12+ |
| `utils-helm-iqgeo-temporal` charts | Checked out locally (`charts/temporal`, `charts/temporal-tenant-controller`, `charts/temporal-om-worker`) |
| OpenBao | Deployed on-prem first — see [OpenBao Standalone Deployment Guide](OpenBao-Standalone-Deployment-Guide) |
| vault-agent injector | Installed (ships with the openbao-server chart) for om-worker sidecar injection |
| PostgreSQL | `temporal` + `temporal_visibility` stores, plus per-tenant `iqgeo_*` databases |
| `container-registry` imagePullSecret | Pull images from `harbor.delivery.iqgeo.cloud` in each target namespace |
| Temporal server image | The **claim-mapper build** (`temporal-claim-mapper`) — the stock `temporalio/server` image cannot authorize SA tokens |

> **OpenBao first.** Clients need OpenBao's `kubernetes` auth backend and the
> tenant namespace before om-worker can fetch secrets. Stand up OpenBao using
> the [OpenBao Standalone Deployment Guide](OpenBao-Standalone-Deployment-Guide)
> (on-prem mode), then continue here.

---

## Step 1 — Deploy Temporal server

### Temporal values reference

The on-prem (same-cluster) values configure the server with no gRPC ingress and
in-cluster persistence. Key sections (full file:
`examples/same-cluster/temporal.yaml`):

```yaml
# temporal-on-prem-values.yaml
server:
  enabled: true
  config:
    numHistoryShards: 128
    namespaces:
      create: true            # same-cluster can create the default namespace
      namespace:
        - name: default
          retention: 168h     # 7d
    persistence:
      defaultStore: default
      visibilityStore: visibility
      datastores:
        default:
          sql:
            pluginName: postgres12_pgx
            driverName: postgres12_pgx
            connectProtocol: tcp
            existingSecret: temporal-postgres-password
            secretKey: password
            createDatabase: true
            manageSchema: true
            tls:
              enabled: true                 # managed Postgres (RDS) enforces SSL
              enableHostVerification: false # endpoint CN ≠ connectAddr
        visibility:
          sql:
            pluginName: postgres12_pgx
            driverName: postgres12_pgx
            connectProtocol: tcp
            existingSecret: temporal-postgres-password
            secretKey: password
            createDatabase: true
            manageSchema: true
            tls:
              enabled: true
              enableHostVerification: false

  frontend:
    replicaCount: 1
    ingress:
      enabled: false           # on-prem: no gRPC ingress, internal service only
  history:
    replicaCount: 1
  matching:
    replicaCount: 1
  worker:
    replicaCount: 1

admintools:
  enabled: true

web:
  enabled: true
  ingress:
    enabled: false             # reach the UI via port-forward on-prem
```

### Deploy command

```bash
# Set environment
export KUBECONFIG=/path/to/kubeconfig
export TEMPORAL_NAMESPACE="temporal-system"
export DB_HOST="postgres.db.svc.cluster.local"

# Create namespace + DB password secret
kubectl create namespace "$TEMPORAL_NAMESPACE"
kubectl -n "$TEMPORAL_NAMESPACE" create secret generic temporal-postgres-password \
  --from-literal=password="$TEMPORAL_DB_PASSWORD"

# Deploy Temporal server
helm upgrade --install temporal ./charts/temporal \
  --namespace "$TEMPORAL_NAMESPACE" \
  --wait --timeout 600s \
  -f examples/same-cluster/temporal.yaml \
  --set server.config.persistence.datastores.default.sql.host="$DB_HOST" \
  --set server.config.persistence.datastores.visibility.sql.host="$DB_HOST"
```

**Verify:**

```bash
kubectl -n "$TEMPORAL_NAMESPACE" get pods        # server pods healthy
kubectl -n "$TEMPORAL_NAMESPACE" exec deploy/temporal-admintools -- \
  temporal operator namespace list
```

---

## Step 2 — Deploy the tenant-controller

The tenant-controller runs alongside Temporal and reconciles `Tenant` CRs into
Temporal namespaces and OpenBao tenant namespaces.

```bash
kubectl create namespace tenant-controller-system

helm upgrade --install tenant-controller ./charts/temporal-tenant-controller \
  --namespace tenant-controller-system \
  --wait --timeout 600s \
  -f examples/cross-cluster/temporal-tenant-controller.yaml \
  --set temporal.address=temporal-frontend.temporal-system.svc.cluster.local:7233 \
  --set temporal.tls=false \
  --set tenantPlumbing.cohortNamespace=temporal-system \
  --set tenantPlumbing.openBaoNamespace=openbao-system \
  --set tenantPlumbing.openBaoAddress=http://openbao.openbao-system.svc.cluster.local:8200 \
  --set tenantPlumbing.openBaoAuthPath=kubernetes
```

> On-prem uses the in-cluster OpenBao service URL and native `kubernetes` auth.
> Adjust `openBaoNamespace` / `openBaoAddress` to match your OpenBao release.

**Verify:**

```bash
kubectl -n tenant-controller-system get pods                  # controller Running
kubectl -n tenant-controller-system logs deploy/tenant-controller
kubectl get crd tenants.iqgeo.com                             # CRD installed
```

---

## Step 3 — Create a tenant

Apply a `Tenant` CR. The controller creates the Temporal namespace plus the
OpenBao tenant namespace, policy, and Kubernetes auth role.

```bash
kubectl apply -f - <<EOF
apiVersion: iqgeo.com/v1
kind: Tenant
metadata:
  name: acme-dev
  namespace: tenant-controller-system
spec:
  slug: acme-dev
  temporalNamespace: acme-dev
  retention: 168h
EOF
```

**Verify:**

```bash
# Temporal namespace created
kubectl -n temporal-system exec deploy/temporal-admintools -- \
  temporal operator namespace describe acme-dev

# OpenBao tenant namespace provisioned (use the tenant admin token)
kubectl -n tenant-controller-system get tenant acme-dev -o jsonpath='{.status}'
```

---

## Step 4 — Deploy om-worker

Each tenant's om-worker runs in its own Kubernetes namespace with a vault-agent
sidecar. On-prem, it authenticates to OpenBao with the **native Kubernetes
ServiceAccount token** and to Temporal with an in-cluster SA token (audience
`temporal`).

### om-worker values reference

Full file: `examples/same-cluster/temporal-om-worker.yaml`.

```yaml
# om-worker-on-prem-values.yaml
slug: acme-dev

temporal:
  # In-cluster Temporal frontend — no TLS in-cluster.
  address: "temporal-frontend.temporal-system.svc.cluster.local:7233"
  namespace: "acme-dev"
  taskQueue: "om-flow-execution"
  tokenAudience: "temporal"

openbao:
  enabled: true
  authType: kubernetes        # on-prem: native k8s auth, no projected JWT
  address: "http://openbao.openbao-system.svc.cluster.local:8200"
  authPath: "auth/kubernetes"
  role: "tenant"
  namespace: "tenant-acme-dev"  # OpenBao tenant ns created by the controller
  tlsSecret: ""                 # empty for in-cluster HTTP

database:
  host: "postgres.iqgeo-system.svc.cluster.local"
  name: "iqgeo_acme_dev"
  username: "iqgeo"
  existingSecret: "iqgeo-db-credentials"
  secretKey: "password"
```

### Deploy command

```bash
NAMESPACE="tenant-acme-dev"

# Label the namespace for vault-agent injection
kubectl create namespace "$NAMESPACE"
kubectl label namespace "$NAMESPACE" \
  openbao-agent-injection=enabled --overwrite

helm upgrade --install om-worker ./charts/temporal-om-worker \
  --namespace "$NAMESPACE" \
  --wait --timeout 600s \
  -f examples/same-cluster/temporal-om-worker.yaml \
  --set database.host="$DB_HOST" \
  --set database.name=iqgeo_acme_dev
```

**Verify injection:**

```bash
# om-worker pod should be 2/2 (worker + vault-agent sidecar)
kubectl -n "$NAMESPACE" get pods
kubectl -n "$NAMESPACE" logs -l app.kubernetes.io/name=temporal-om-worker -c worker
kubectl -n "$NAMESPACE" logs <pod> -c vault-agent
```

---

## Managing tenants

### Adding a tenant

1. Apply a new `Tenant` CR (Step 3) with a unique `slug` / `temporalNamespace`.
2. Deploy an om-worker into the new tenant namespace (Step 4).
3. Ensure the tenant's Kubernetes namespace is allowed by the OpenBao auth role
   — see *Managing boundNamespaces* in the
   [OpenBao Standalone Deployment Guide](OpenBao-Standalone-Deployment-Guide).

### Removing a tenant

1. Uninstall the om-worker release:

   ```bash
   helm uninstall om-worker --namespace tenant-acme-dev
   ```

2. Delete the `Tenant` CR (the controller tears down the Temporal namespace
   per its retention/finalizer policy):

   ```bash
   kubectl -n tenant-controller-system delete tenant acme-dev
   ```

3. Revoke OpenBao access by removing the namespace from the auth role's
   bound namespaces (see the OpenBao guide).

> **Warning:** Deleting a `Tenant` CR is destructive — the Temporal namespace
> and its workflow history are removed. Ensure no workflows need to be drained
> first.

---

## Operational notes

### Temporal auth on-prem

For dev, Temporal auth may be disabled (`server.config` auth off /
`--allow-no-auth`). Keep using the **claim-mapper server image** even on-prem so
the same values promote to cross-cluster without an image swap.

### Reaching the Web UI

On-prem the Web UI has no ingress. Port-forward it:

```bash
kubectl -n temporal-system port-forward svc/temporal-web 8080:8080
# open http://localhost:8080
```

### PostgreSQL schema management

`createDatabase: true` and `manageSchema: true` let the chart create and migrate
the `temporal` / `temporal_visibility` schemas on first install. For managed
Postgres (RDS), keep `tls.enabled: true` with `enableHostVerification: false`
because the endpoint certificate CN does not match the connect address.

### Promoting to cross-cluster

The on-prem and cross-cluster topologies share the same charts. To promote,
enable the gRPC/Web ingresses, switch om-worker `openbao.authType` to JWT, and
follow the cross-cluster phases in the
[Deployment Guide](https://github.com/IQGeo/utils-helm-iqgeo-temporal/blob/main/docs/DEPLOYMENT_GUIDE.md).

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Temporal server pods `CrashLoopBackOff` on start | Cannot reach Postgres or schema not migrated | Check `server.config...sql.host`, the `temporal-postgres-password` secret, and that `manageSchema: true` |
| `temporal operator namespace list` empty | Namespace-create job blocked or auth misconfigured | On-prem the default namespace is created by the chart job; check the job logs in `temporal-system` |
| om-worker pod 1/1 instead of 2/2 (no sidecar) | Namespace not labelled for injection | `kubectl label ns <ns> openbao-agent-injection=enabled --overwrite` |
| vault-agent "permission denied" | om-worker namespace not bound on the OpenBao k8s auth role | Add it to the OpenBao role (see OpenBao guide) and re-run the OpenBao `helm upgrade` |
| om-worker cannot connect to Temporal | Wrong frontend service address | Use `temporal-frontend.temporal-system.svc.cluster.local:7233` (in-cluster, no TLS) |
| Tenant CR stuck without status | tenant-controller cannot reach Temporal or OpenBao | Check controller logs; verify `temporal.address` and `tenantPlumbing.openBaoAddress` |
| `connection refused` to OpenBao | Wrong in-cluster OpenBao URL or scheme | Use `http://openbao.<openbao-ns>.svc.cluster.local:8200` for in-cluster HTTP |
