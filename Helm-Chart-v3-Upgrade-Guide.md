# Upgrade from v2.x to v3.0

> **Note:** This guide is for upgrading the IQGeo Platform Helm chart for Kubernetes deployments. See the [Kubernetes-Deployment-Guide](Kubernetes-Deployment-Guide) for general deployment information.

## Table of Contents

- [Upgrade from v2.x to v3.0](#upgrade-from-v2x-to-v30)
  - [Table of Contents](#table-of-contents)
  - [Overview](#overview)
  - [Breaking Changes](#breaking-changes)
    - [1. Database Configuration Structure](#1-database-configuration-structure)
    - [2. Redis Configuration Structure](#2-redis-configuration-structure)
    - [3. Appserver Configuration](#3-appserver-configuration)
    - [4. Worker Configuration](#4-worker-configuration)
    - [5. CronJob Configuration](#5-cronjob-configuration)
  - [New Features](#new-features)
    - [1. Path-Based Routing for Appservers](#1-path-based-routing-for-appservers)
    - [2. Simplified CronJob Customization](#2-simplified-cronjob-customization)
    - [3. Global Configuration Sections](#3-global-configuration-sections)
    - [4. Image Configuration (IQGeo Prefix-Based Model)](#4-image-configuration-iqgeo-prefix-based-model)
      - [Understanding the Prefix Model](#understanding-the-prefix-model)
      - [How This Differs from Previous Versions](#how-this-differs-from-previous-versions)
      - [Configuration](#configuration)
      - [Generated Image Names](#generated-image-names)
    - [5. OIDC and JWT Authentication](#5-oidc-and-jwt-authentication)
    - [6. Enhanced Secret Management](#6-enhanced-secret-management)
  - [Migration Steps](#migration-steps)
    - [Step 1: Create Kubernetes Secrets](#step-1-create-kubernetes-secrets)
    - [Step 2: Update values.yaml](#step-2-update-valuesyaml)
    - [Step 3: Update CronJob Configuration](#step-3-update-cronjob-configuration)
    - [Step 4: Test Deployment](#step-4-test-deployment)
  - [Rollback](#rollback)
  - [Additional Resources](#additional-resources)
  - [Support](#support)

## Overview

Version 3.0 introduces significant architectural improvements with better configuration management, streamlined cronjobs, and enhanced support for multi-deployment scenarios.

## Breaking Changes

### 1. Database Configuration Structure

**Old (v2.x):**
```yaml
platform:
  db:
    db_host: mydb.example.com
    db_port: 5432
    db_user: postgres
    db_pass: password
    db_instance: iqgeo
```

**New (v3.0):**
```yaml
global:
  db:
    host: mydb.example.com
    port: 5432
    name: iqgeo
    auth:
      existingSecret: db-credentials
      usernameKey: username
      passwordKey: password
```

**Migration:**
- Database configuration moved to `global.db` section
- Credentials should now use Kubernetes secrets via `auth.existingSecret`
- Field names normalized: `db_host` → `host`, `db_instance` → `name`

### 2. Redis Configuration Structure

**v3.0 now deploys Redis by default via a subchart.** No configuration needed for internal Redis.

**If using external Redis:**
```yaml
redis:
  enabled: false  # Disable internal Redis

global:
  redisClient:
    host: redis.example.com  # Your external Redis host
    port: 6379
    auth:
      enabled: true
      secretName: redis-credentials
      secretPasswordKey: password
    handleOlderPlatformVersions: true  # For Platform < 7.4.10: generates Redis connection strings with embedded credentials
```

**Migration:**
- Chart now deploys Redis by default
- For external Redis: set `redis.enabled: false` and configure `global.redis`
- `handleOlderPlatformVersions: true` only needed for Platform < 7.4.10

### 3. Appserver Configuration

**Old (v2.x):**
```yaml
platform:
  # Main platform configuration

specialDeployment1:
  enabled: true
  # Configuration for additional deployment
```

**New (v3.0):**
```yaml
# Default configuration
appserver:
  enabled: true
  image:
    repository: iqgeo-myproj-appserver
  # ... other defaults

# Deployment definitions
appserverGroups:
  - name: default-appserver

  - name: custom-appserver
    path: /modules/custom
    resources:
      limits:
        cpu: 2000m
```

**Migration:**
- **Breaking**: `specialDeployment1`, `specialDeployment2`, etc. sections are replaced by `appserverGroups` array
- Default configuration in `appserver` section
- Actual deployments defined in `appserverGroups` array
- Each deployment can override any default setting
- New `path` property for ingress-based traffic routing
- Multiple appservers can now be defined in a single, consistent structure

### 4. Worker Configuration

**New Structure (v3.0):**
```yaml
# Default configuration
worker:
  enabled: true
  taskQueues: []
  taskWorkers: 2
  # ... other defaults

# Deployment definitions
workerGroups:
  - name: worker
    taskWorkers: 4
```

**Migration:**
- Similar pattern to appserverGroups
- Each worker can process specific task queues
- Better support for specialized worker pools
- Workers with empty `taskQueues` list process all queues not assigned to other workers

### 5. CronJob Configuration

**v3.0 introduces simplified custom cronjob creation:**

```yaml
# Default configuration for all cronjobs
cronjob:
  enabled: true
  resources:
    limits:
      cpu: 1000m
      memory: 1Gi
  includeSharedData: true

# Built-in and custom cronjobs
cronjobs:
  # Built-in cronjobs (maintain, dbVacuum, replicationExport, etc.)
  maintain:
    schedule: "30 03 * * *"
    maintains: "transaction_logs usage_stats replicas statistics"
    includeSharedData: false
  
  # Custom cronjobs - just add to the dict!
  customCleanup:
    schedule: "0 2 * * *"
    command:
      - /bin/bash
      - -c
      - |
        echo "Running cleanup"
        # Your commands here
    resources:
      limits:
        cpu: 500m
        memory: 512Mi
```

**Key Improvements:**
- **Easy customization**: Add custom cronjobs directly to the `cronjobs` dict
- **Shared defaults**: Common settings in `cronjob` section inherited by all jobs
- **Flexible commands**: Use `commandRef` for predefined commands or `command` for inline scripts
- **Per-job overrides**: Override any default setting per cronjob
- CronJob names automatically normalized to kebab-case for Kubernetes compliance

## New Features

### 1. Path-Based Routing for Appservers

You can now route different URL paths to different appserver deployments:

```yaml
appserverGroups:
  - name: default-appserver
  - name: comms-appserver
    path: /modules/comms
  - name: customer-appserver
    path: /modules/customer
```

### 2. Simplified CronJob Customization

```yaml
cronjobs:
  maintain:
    maintains: "transaction_logs usage_stats"
  customCleanup:
    enabled: true
    schedule: "0 2 * * *"
    command:
      - /bin/bash
      - -c
      - |
        # Your custom commands
```

### 3. Global Configuration Sections

Common configuration now lives in `global` section and is automatically shared across all resources:
- `global.db` - Database connection
- `global.hostname` and `global.dnsZone` - URL generation
- `global.redisClient` - Redis/cache configuration
- `global.imagePrefix` - IQGeo-specific: Short project identifier used in automated image naming. Use your organization or project name, for example.

### 4. Image Configuration (IQGeo Prefix-Based Model)

> **Note**: This section describes IQGeo's custom image naming approach, which simplifies configuration and reduces errors. It differs from other Kubernetes/Helm practices where image repositories are specified explicitly per component.

#### Understanding the Prefix Model

IQGeo's v3.0 chart uses a **prefix-based image naming pattern** where:
- You provide a **short project identifier** (`imagePrefix`).
- You specify your **container registry** path (`projectRegistry`).
- You set a **version tag** (`tag`).

The chart then automatically constructs image names by combining these values:
```
{projectRegistry}/iqgeo-{imagePrefix}-{component}:{tag}
```

#### How This Differs from Previous Versions

In previous versions of the IQGeo Helm charts, you explicitly specified the image repository and there wasn't a clear convention for using the tools image. For example:
```yaml
# Previous approach
image:
  repository: harbor.delivery.iqgeo.cloud/myproj/iqgeo-appserver:7.2.4
```

IQGeo's new template instead uses an identifier to construct these names following a consistent pattern `iqgeo-{imagePrefix}-appserver` and `iqgeo-{imagePrefix}-tools`:
```yaml
# IQGeo image prefix model 
global:
  imagePrefix: myproj
image:
  projectRegistry: harbor.delivery.iqgeo.cloud/myproj
  tag: 7.2.4
```

If your project generates images that do not follow this naming convention, you can still override individual image repositories:
```yaml
# Alternative approach, for when image names don't follow new convention
image:
  appserver: 
    repository: harbor.delivery.iqgeo.cloud/myproj/iqgeo-appserver:7.2.4
  tools: 
    repository: harbor.delivery.iqgeo.cloud/myproj/iqgeo-tools:7.2.4
```

#### Configuration

```yaml
global:
  imagePrefix: myproj      # Your project identifier

image:
  projectRegistry: "harbor.delivery.iqgeo.cloud/myproj"  # Registry path where images are stored
  tag: "7.2.4"            # Version tag applied to all components
  pullPolicy: IfNotPresent
  appserver:
    # repository: "custom/path"  # Optional: override for specific component
  tools:
    # repository: "custom/path"  # Optional: override for specific component
```

#### Generated Image Names

With the configuration above, the chart constructs these image references:
- `harbor.delivery.iqgeo.cloud/myproj/iqgeo-myproj-appserver:7.2.4`
- `harbor.delivery.iqgeo.cloud/myproj/iqgeo-myproj-worker:7.2.4`
- `harbor.delivery.iqgeo.cloud/myproj/iqgeo-myproj-tools:7.2.4`

**Why This Prefix Model?**
- **Single version source**: Update the tag once, all components update automatically.
- **Consistency**: All images follow the same naming convention.
- **Error reduction**: No manual image path specifications for each component.
- **Easier maintenance**: Clear, predictable image names tied to your project identifier.

### 5. OIDC and JWT Authentication

Built-in support for OIDC and JWT authentication:

```yaml
appserver:
  oidc:
    enabled: true
    issuer: "https://keycloak.example.com/auth/realms/master"
    clientId: "iqgeo-oidc"
    clientSecret:
      secretName: "oidc-client-secret"
      secretKey: "oidc-client-secret"
    services: ["discovery","authorization","access_token","user_info","end_session","refresh_access_token"]
    responseTypes: ["code"]
    scopes: ["openid", "profile", "roles"]
  
  jwt:
    enabled: false
    issuer: ""
    audience: ""
    userNameClaim: ""
    rolesClaim: ""
```

### 6. Enhanced Secret Management

All sensitive configuration now supports Kubernetes secrets:
- Database credentials via `global.db.auth.existingSecret`
- Redis passwords via `global.redisClient.auth.secretName`
- OIDC secrets via dedicated secret references

## Migration Steps

### Step 1: Create Kubernetes Secrets

Create secrets for database and Redis credentials:

```bash
# Database credentials
kubectl create secret generic db-credentials \
  --from-literal=username="postgres" \
  --from-literal=password="<your-password>" \
  -n <your-namespace>

# Redis credentials (if using external Redis with auth)
kubectl create secret generic redis-credentials \
  --from-literal=password="<redis-password>" \
  -n <your-namespace>

# OIDC credentials (if using OIDC authentication)
kubectl create secret generic oidc-client-secret \
  --from-literal=oidc-client-secret="<client-secret>" \
  -n <your-namespace>
```

### Step 2: Update values.yaml

Convert your v2.x values.yaml to v3.0 structure:

```yaml
# Old v2.x example
platform:
  db:
    db_host: mydb.example.com
    db_port: 5432
    db_user: postgres
    db_pass: mypassword
    db_instance: iqgeo
  appcache:
    type: redis
    host: redis.example.com

# New v3.0 equivalent
global:
  imagePrefix: myproj  # Short project name for image repositories
  db:
    host: mydb.example.com
    port: 5432
    name: iqgeo
    auth:
      existingSecret: db-credentials
      usernameKey: username
      passwordKey: password
  redisClient:
    host: redis.example.com
    port: 6379
    auth:
      enabled: true
      secretName: redis-credentials
      secretPasswordKey: password

appserverGroups:
  - name: default-appserver
```

### Step 3: Update CronJob Configuration

Convert cronjob configuration to new dict-based structure:

```yaml
# Set defaults for all cronjobs
cronjob:
  resources:
    limits:
      cpu: 1000m
      memory: 1Gi

# Configure individual cronjobs
cronjobs:
  maintain:
    enabled: true
    maintains: "transaction_logs usage_stats replicas statistics"
  dbVacuum:
    enabled: true
  replicationExport:
    enabled: true  # or false if not using Anywhere
```

### Step 4: Test Deployment

1. Test with dry-run:
```bash
helm upgrade --install iqgeo oci://harbor.delivery.iqgeo.cloud/helm/iqgeo-platform \
  --version 3.0.0 \
  -f values.yaml \
  --dry-run
```

2. Deploy to test environment:
```bash
helm upgrade --install iqgeo oci://harbor.delivery.iqgeo.cloud/helm/iqgeo-platform \
  --version 3.0.0 \
  -f values.yaml \
  -n <namespace>
```

3. Verify all resources:
```bash
kubectl get all -n <namespace>
kubectl get cronjobs -n <namespace>
kubectl get secrets -n <namespace>
```

## Rollback

If you need to rollback to v2.x:

```bash
helm rollback iqgeo -n <namespace>
```

Or specify a specific revision:

```bash
helm rollback iqgeo <revision-number> -n <namespace>
```

## Additional Resources

- [Kubernetes Deployment Guide](Kubernetes-Deployment-Guide) - Complete Kubernetes deployment documentation
- [Rancher UI Deployment Guide](Rancher-UI-Deployment-Guide) - Deployment via Rancher UI
- IQGeo Platform Helm chart repository - Contains example configurations and annotated values.yaml

## Support

For issues or questions about upgrading, please contact the IQGeo Platform team.
