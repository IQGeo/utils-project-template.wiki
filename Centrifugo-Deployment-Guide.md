# Centrifugo Deployment Guide

This guide covers deploying **Centrifugo real-time messaging** alongside the IQGeo Platform, which is required for the **Notification Manager** module.

Two deployment modes are available. Choose based on your environment:

| Mode | When to use |
|------|-------------|
| **Option A — External** (recommended for production) | Production and any environment where Centrifugo needs independent lifecycle, HA scaling, or is shared across tenants |
| **Option B — Internal subchart** | Development and staging — single `helm upgrade` deploys everything |

---

## Contents

- [Architecture Overview](#architecture-overview)
- [Prerequisites](#prerequisites)
- [Credentials & Secrets](#credentials--secrets)
- [Option A — External Centrifugo](#option-a--external-centrifugo)
  - [1. Create the shared secret](#1-create-the-shared-secret)
  - [2. Deploy Centrifugo](#2-deploy-centrifugo)
  - [3. Wire the platform](#3-wire-the-platform)
  - [4. WebSocket ingress](#websocket-ingress)
- [Option B — Internal Centrifugo subchart](#option-b--internal-centrifugo-subchart)
  - [Limitations](#limitations)
  - [Configuration](#configuration)
  - [WebSocket ingress](#websocket-ingress-1)
- [Verification](#verification)
- [Upgrading Centrifugo](#upgrading-centrifugo)
- [Rollback](#rollback)
- [Troubleshooting](#troubleshooting)

---

## Architecture Overview

```
Browser Clients
     │  WebSocket /modules/notification_manager/websocket
     │  (via ingress → Centrifugo port 8000)
     ▼
┌─────────────────────┐   proxy-connect auth call (POST)
│ Centrifugo          │ ─────────────────────────────────► IQGeo Platform Appserver
│ iqgeo-centrifugo    │   http://iqgeo-platform:8080/modules/   (authorises each client)
│ port 8000 external  │   notification_manager/api/v1/authorize
│ port 9000 internal  │
└─────────────────────┘
     │  Redis engine (db index 2)
     ▼
┌──────────────────────┐
│ Redis                │  shared with platform (indices 0–1)
│ iqgeo-redis-master   │
│ port 6379            │
└──────────────────────┘

IQGeo Platform Appserver ──► HTTP API  http://iqgeo-centrifugo:9000/api
                              Auth: apikey $CENTRIFUGO_HTTP_API_KEY
```

**Key points:**
- Centrifugo and the platform run in the **same namespace**.
- Client authentication uses the **proxy-connect** model — Centrifugo calls the platform to verify each WebSocket connection; no JWT signing is needed in the appserver.
- The platform publishes real-time messages via the **Centrifugo HTTP API** (port 9000) using `CENTRIFUGO_HTTP_API_KEY`.
- Message history is stored in the application database, not in Centrifugo.

---

## Prerequisites

| Requirement | Detail |
|-------------|--------|
| Kubernetes | v1.24+ |
| Helm | v3.12+ |
| Harbor access | `harbor.delivery.iqgeo.cloud` — run `helm registry login harbor.delivery.iqgeo.cloud` |
| IQGeo Platform | Deployed in the target namespace with Redis running |
| Redis db index 2 | Must be available; platform uses indices 0–1 |

---

## Credentials & Secrets

A single Kubernetes Secret (`centrifugo-secrets`) must contain the following key:

| Key | Used by | Description |
|-----|---------|-------------|
| `CENTRIFUGO_HTTP_API_KEY` | Centrifugo + Platform appserver | Shared API key authenticating HTTP API calls from the platform |

> **Important:** Both the Centrifugo release and the platform release must share the exact same `CENTRIFUGO_HTTP_API_KEY` value.

### Create the secret (Option A / bring-your-own)

```bash
kubectl create secret generic centrifugo-secrets \
  --from-literal=CENTRIFUGO_HTTP_API_KEY=$(openssl rand -hex 32) \
  --namespace <namespace>
```

> **Option B note:** When using the internal subchart (`centrifugo.enabled=true`) with no `existingSecret` override, the platform chart auto-generates `centrifugo-secrets` and preserves values across upgrades. You do not need to create it manually.

---

## Option A — External Centrifugo

Centrifugo is deployed as a **separate Helm release** and the platform is pointed at it. This is the recommended approach for production.

### 1. Create the shared secret

See [Credentials & Secrets](#credentials--secrets) above.

### 2. Deploy Centrifugo

Create a values file for the Centrifugo release (`centrifugo-values.yaml`):

```yaml
centrifugo:
  existingSecret: centrifugo-secrets

  config:
    engine:
      type: redis
      redis:
        address: "redis://iqgeo-redis-master:6379/2"
    client:
      allowed_origins:
        - "https://wfm.example.com"   # replace with your public WFM hostname
      proxy:
        connect:
          enabled: true
          # Default assumes Helm release name is 'iqgeo-platform'.
          # Update if your platform release or service name differs.
          endpoint: "http://iqgeo-platform:8080/modules/notification_manager/api/v1/authorize"
          http_headers:
            - Cookie
            - Authorization
            - Origin
            - User-Agent
            - X-Forwarded-For
            - X-Real-Ip
            - X-Request-Id
            - X-CSRF-Token
    websocket:
      handler_prefix: "/modules/notification_manager/websocket"

  # If Redis requires authentication:
  # env:
  #   CENTRIFUGO_ENGINE_REDIS_USER: default
  # envSecret:
  #   - name: CENTRIFUGO_ENGINE_REDIS_PASSWORD
  #     secretKeyRef:
  #       name: <redis-secret>
  #       key: redis-password
```

Deploy:

```bash
helm upgrade --install centrifugo \
  oci://harbor.delivery.iqgeo.cloud/helm/iqgeo-centrifugo \
  --version 1.0.3 \
  --namespace <namespace> \
  --values centrifugo-values.yaml \
  --wait --timeout 5m
```

### 3. Wire the platform

Add the following to your platform values override (or a dedicated overlay file):

```yaml
global:
  centrifugoClient:
    url: "http://iqgeo-centrifugo:9000"   # internal API port (not the WebSocket port 8000)
    apiKeySecret:
      existingSecret: centrifugo-secrets
      key: CENTRIFUGO_HTTP_API_KEY
```

Then upgrade the platform release:

```bash
helm upgrade --install iqgeo-platform \
  oci://harbor.delivery.iqgeo.cloud/helm/iqgeo-platform \
  --namespace <namespace> \
  -f values.yaml \
  -f centrifugo-platform-overlay.yaml
```

The chart will inject the following env vars into every appserver and worker pod:

| Variable | Value |
|----------|-------|
| `CENTRIFUGO_API_URL` | `http://iqgeo-centrifugo:9000/api` |
| `CENTRIFUGO_HTTP_API_KEY` | from `centrifugo-secrets` |

### WebSocket ingress

The platform Helm chart **automatically creates** a dedicated `ingress-centrifugo` Ingress resource that routes `/modules/notification_manager/websocket` → Centrifugo port 8000 when `ingress.enabled=true` and `global.centrifugoClient.websocket.serviceName` is set.

Add `websocket.serviceName` to your values:

```yaml
global:
  centrifugoClient:
    url: "http://iqgeo-centrifugo:9000"
    apiKeySecret:
      existingSecret: centrifugo-secrets
      key: CENTRIFUGO_HTTP_API_KEY
    websocket:
      serviceName: "iqgeo-centrifugo"   # K8s service name in the same namespace
```

The generated ingress merges the standard `ingress.annotations` (cert-manager, SSL redirect, etc.) with WebSocket-appropriate overrides:
- `nginx.ingress.kubernetes.io/proxy-read-timeout: "3600"`
- `nginx.ingress.kubernetes.io/proxy-send-timeout: "3600"`
- `nginx.ingress.kubernetes.io/proxy-http-version: "1.1"`

Override individual annotations via `global.centrifugoClient.websocket.annotations` in your values.

---

## Option B — Internal Centrifugo subchart

Centrifugo is deployed **as part of the platform Helm release**. Useful for dev/staging where a single `helm upgrade` is preferred.

### Limitations

> **⚠ Read before using in production:**
> - The default engine is `memory` — **messages are not shared across pods**. If `replicaCount > 1`, only clients on the same pod receive messages. Switch to Redis for any multi-replica or production deployment.
> - The auto-generated secret (`centrifugo-secrets`) is created once and preserved on upgrade, but is not backed up externally. If the namespace is deleted, the key is lost.
> - The proxy-connect endpoint defaults to `http://iqgeo-platform/...`. If you have set `nameOverride` on the platform chart, update this endpoint to match.

### Configuration

Add to your platform `values.yaml` (or a dedicated overlay):

```yaml
centrifugo:
  enabled: true
  centrifugo:     # note: double nesting — outer 'centrifugo' is the chart alias, inner is subchart values
    config:
      engine:
        # Switch to Redis for HA / production:
        # type: redis
        # redis:
        #   address: "redis://iqgeo-redis-master:6379/2"
        type: memory
      client:
        allowed_origins:
          - "https://wfm.example.com"   # replace with your public WFM hostname
        # proxy-connect endpoint — update if nameOverride is set on the platform chart
        # proxy:
        #   connect:
        #     endpoint: "http://my-platform-name/modules/notification_manager/api/v1/authorize"
```

To bring your own secret instead of auto-generating one:

```yaml
centrifugo:
  enabled: true
  centrifugo:
    existingSecret: my-centrifugo-secrets   # must contain CENTRIFUGO_HTTP_API_KEY

global:
  centrifugoClient:
    apiKeySecret:
      existingSecret: my-centrifugo-secrets
      key: CENTRIFUGO_HTTP_API_KEY
```

### WebSocket ingress

The platform Helm chart automatically creates the `ingress-centrifugo` Ingress in internal mode — no manual ingress configuration is needed. The service name resolves to `iqgeo-centrifugo` automatically when `centrifugo.enabled=true`.

---

## Verification

### 1. Confirm Centrifugo pod is running

```bash
kubectl get pods -n <namespace> | grep centrifugo
# Expected: iqgeo-centrifugo-xxxxx   1/1   Running
```

### 2. Confirm Centrifugo health endpoint

```bash
kubectl exec -n <namespace> deploy/iqgeo-centrifugo -- \
  sh -lc 'wget -qO- http://127.0.0.1:9000/health'
# Expected: {}
```

### 3. Confirm platform env vars are injected

```bash
kubectl exec -n <namespace> deploy/<appserver-deployment> -- \
  env | grep CENTRIFUGO
# Expected:
# CENTRIFUGO_API_URL=http://iqgeo-centrifugo:9000/api
# CENTRIFUGO_HTTP_API_KEY=<your-key>
```

### 4. Confirm API key matches between platform and Centrifugo

```bash
kubectl get secret centrifugo-secrets -n <namespace> \
  -o jsonpath='{.data.CENTRIFUGO_HTTP_API_KEY}' | base64 -d
```

Both the Centrifugo pod and the platform appserver must use the same value.

### 5. Confirm proxy-connect endpoint is reachable from Centrifugo

```bash
kubectl exec -n <namespace> deploy/iqgeo-centrifugo -- \
  sh -lc 'wget -S -O- --post-data="{}" \
    --header="Content-Type: application/json" \
    http://iqgeo-platform:8080/modules/notification_manager/api/v1/authorize 2>&1 | head -5'
# Expected: HTTP/1.1 200 or 401 (reachable — not a network error)
```

### 6. Confirm browser WebSocket connects

Open Workflow Manager in a browser and inspect the `/modules/notification_manager/websocket` request in DevTools. Expected: `101 Switching Protocols`, connection stays open.

---

## Upgrading Centrifugo

For the external Centrifugo release (`iqgeo-centrifugo` chart):

```bash
helm upgrade centrifugo \
  oci://harbor.delivery.iqgeo.cloud/helm/iqgeo-centrifugo \
  --version <new-version> \
  --namespace <namespace> \
  -f centrifugo-values.yaml

kubectl rollout status deployment/iqgeo-centrifugo -n <namespace>
```

For the internal subchart, update `centrifugo.centrifugo.image.tag` in your values and upgrade the platform release normally.

---

## Rollback

```bash
helm history centrifugo -n <namespace>
helm rollback centrifugo <revision-number> -n <namespace>
kubectl rollout status deployment/iqgeo-centrifugo -n <namespace>
```

---

## Troubleshooting

### Clients cannot connect via WebSocket

| Check | Command |
|-------|---------|
| Centrifugo pod running | `kubectl get pods -n <ns> \| grep centrifugo` |
| Health endpoint | `kubectl exec deploy/iqgeo-centrifugo -- sh -lc 'wget -qO- http://127.0.0.1:9000/health'` |
| Ingress rule exists | `kubectl get ingress -n <ns>` — confirm `ingress-centrifugo` targets Centrifugo port 8000 |
| Correct WebSocket prefix | Confirm `centrifugo.config.websocket.handler_prefix=/modules/notification_manager/websocket` |

### Platform cannot publish messages

| Check | Command |
|-------|---------|
| `CENTRIFUGO_API_URL` injected | `kubectl exec deploy/<appserver> -- env \| grep CENTRIFUGO_API_URL` |
| `CENTRIFUGO_HTTP_API_KEY` injected | `kubectl exec deploy/<appserver> -- env \| grep CENTRIFUGO_HTTP_API_KEY` |
| Keys match between releases | Compare output of `kubectl get secret centrifugo-secrets -o jsonpath='{.data.CENTRIFUGO_HTTP_API_KEY}' \| base64 -d` in both the Centrifugo and platform pod contexts |

### proxy-connect authorization failures

| Check | Detail |
|-------|--------|
| Endpoint reachable | Run the `wget` check from [Step 5 of Verification](#5-confirm-proxy-connect-endpoint-is-reachable-from-centrifugo) |
| Correct service DNS | Default is `iqgeo-platform`. If the platform release/service has a different name, update the `proxy.connect.endpoint` |
| Required headers forwarded | Ensure `Cookie` is in `centrifugo.config.client.proxy.connect.http_headers` |

### Centrifugo pod in CrashLoopBackOff

```bash
kubectl describe pod -n <namespace> <centrifugo-pod>
kubectl logs -n <namespace> <centrifugo-pod> --previous
```

Common causes:
- Missing `centrifugo-secrets` secret (or wrong key names)
- `memory` engine with `replicaCount > 1`
- Redis unreachable at startup
- Missing `CENTRIFUGO_ENGINE_REDIS_PASSWORD` when Redis auth is enabled
- Invalid values under `centrifugo.env`

### Messages not reaching all clients (memory engine)

If you have `engine.type: memory` and `replicaCount > 1`, messages only reach clients on the pod that published them. Switch to Redis engine:

```yaml
centrifugo:
  centrifugo:
    config:
      engine:
        type: redis
        redis:
          address: "redis://iqgeo-redis-master:6379/2"
```
