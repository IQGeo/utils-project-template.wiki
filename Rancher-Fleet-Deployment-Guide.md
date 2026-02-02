This guide covers deploying IQGeo using Rancher Continuous Delivery (Fleet) for GitOps-based deployments.

## Contents

- [Prerequisites](#prerequisites)
- [Repository setup](#repository-setup)
- [Deploy via Rancher UI](#deploy-via-rancher-ui)
- [Deploy via GitRepo YAML](#deploy-via-gitrepo-yaml)
- [Managing deployments](#managing-deployments)
- [Multi-environment setup](#multi-environment-setup)
- [Troubleshooting](#troubleshooting)

## Prerequisites

- [Project configuration](https://github.com/IQGeo/utils-project-template/blob/master/README.md#configure-the-project) completed
- [Kubernetes configuration](Kubernetes-Deployment-Guide#configuration-for-all-kubernetes-deployments) completed
- Rancher Server with Fleet installed (pre-installed in Rancher 2.5+)
- Kubernetes cluster(s) registered with Rancher
- Git repository containing your project
- Container images built and pushed to registry (see [GitHub Actions Image Build Guide](GitHub-Actions-Image-Build-Guide))
- Rancher cluster access with GitRepo creation permissions

## Repository setup

### Step 1: Prepare your Git repository

Your repository should contain:

```
your-project/
├── .iqgeorc.jsonc
├── deployment/
│   ├── values.yaml
│   ├── values-<env>.yaml    # Optional: environment-specific values
│   └── fleet.yaml
```

Create a values file for each environment you want to deploy to (for example, `values-dev.yaml`, `values-staging.yaml`, `values-prod.yaml`).

### Step 2: Create fleet.yaml

Create `deployment/fleet.yaml`:

```yaml
defaultNamespace: iqgeo-platform

helm:
  repo: oci://harbor.delivery.iqgeo.cloud/helm
  chart: iqgeo-platform
  valuesFiles:
    - values.yaml

targetCustomizations:
- name: production
  clusterSelector:
    matchLabels:
      env: production
  helm:
    valuesFiles:
      - values.yaml
      - values-prod.yaml
```

Add additional `targetCustomizations` entries for other environments (staging, dev) as needed.

### Step 3: Verify Helm values

Ensure your `deployment/values.yaml` and environment-specific values files are properly configured. See [Kubernetes configuration](Kubernetes-Deployment-Guide#configuration-for-all-kubernetes-deployments) for details.

## Deploy via Rancher UI

### Step 1: Access Fleet

1. Log in to Rancher.
1. Navigate to **Continuous Delivery** in the left sidebar.

### Step 2: Create GitRepo

1. Click **Git Repos**.
1. Click **Create**.

### Step 3: Configure GitRepo

1. Enter **Name**: `iqgeo-platform-deployment` (or your project name).
1. Enter **Repository URL**:
   - HTTPS: `https://github.com/your-org/your-project.git`
   - SSH: `git@github.com:your-org/your-project.git`
1. Enter **Branch**: `main` (or your deployment branch).
1. Configure **Authentication** (if using private repository):
   - HTTPS: Add username/password or token
   - SSH: Add SSH private key
1. Enter **Paths**: `deployment/fleet.yaml`.
1. Select target clusters:
   - Click **Deploy to target clusters**.
   - Choose clusters by labels (matching your `fleet.yaml` configuration).
1. Click **Create**.

### Step 4: Monitor deployment

1. View deployment status in **Git Repos** list.
1. Click on the GitRepo name to see detailed status.
1. Check individual cluster deployments.

## Managing deployments

### View deployment status

**Via Rancher UI:**
- Navigate to **Continuous Delivery** → **Git Repos**.
- Find your GitRepo and view status indicators.

**Via kubectl:**
```bash
# List GitRepos
kubectl get gitrepos -n fleet-local

# View detailed status
kubectl describe gitrepo iqgeo-platform -n fleet-local

# Check deployed resources
kubectl get bundles -n fleet-local
```

### Update deployments

Fleet automatically detects and deploys Git changes:

1. Make changes to your values files.
1. Commit and push to Git:
   ```bash
   git add deployment/values-prod.yaml
   git commit -m "Update production configuration"
   git push
   ```
1. Fleet automatically deploys within the poll interval (default 15s).

### Force sync

**Via Rancher UI:**
- Click the **Force Update** button on the GitRepo.

**Via kubectl:**
```bash
kubectl annotate gitrepo iqgeo-platform -n fleet-local \
  field.cattle.io/force-update="$(date +%s)"
```

### Rollback

Revert Git commit:
```bash
git revert <commit-hash>
git push
```

Fleet will automatically deploy the reverted configuration.

## Multi-environment setup

### Single GitRepo with target customizations

Use one GitRepo with environment-specific customizations in `fleet.yaml` (as shown in [Step 2](#step-2-create-fleetyaml)).

### Multiple GitRepos per environment

Create separate GitRepos for each environment using different branches:

```yaml
# Production GitRepo
apiVersion: fleet.cattle.io/v1alpha1
kind: GitRepo
metadata:
  name: iqgeo-platform-prod
  namespace: fleet-local
spec:
  repo: https://github.com/your-org/your-project.git
  branch: production
  paths:
  - deployment/fleet.yaml
  targets:
  - clusterSelector:
      matchLabels:
        env: production
```

## Troubleshooting

### GitRepo not syncing

Check GitRepo status:
```bash
kubectl describe gitrepo iqgeo-platform -n fleet-local
```

Common causes:
- Authentication failure - Verify credentials
- Invalid repository URL - Check URL format
- Branch doesn't exist - Verify branch name

### Deployment failing

Check bundle status:
```bash
kubectl get bundles -n fleet-local
kubectl describe bundle <bundle-name> -n fleet-local
```

Common issues:
- Invalid Helm values - Validate values files
- Missing secrets - Ensure required secrets exist in target namespace
- Image pull errors - Verify registry credentials

View deployment logs:
```bash
kubectl get pods -n fleet-local
kubectl logs <fleet-agent-pod> -n fleet-local
```

### Helm chart not found

Verify OCI registry URL in `fleet.yaml`:
```yaml
helm:
  repo: oci://harbor.delivery.iqgeo.cloud/helm
  chart: iqgeo-platform
```

Test manually:
```bash
helm pull oci://harbor.delivery.iqgeo.cloud/helm/iqgeo-platform
```

### Values not being applied

Check values file paths in `fleet.yaml`:
```yaml
helm:
  valuesFiles:
    - values.yaml  # Relative to fleet.yaml location
```

Verify files exist:
```bash
ls -la deployment/values.yaml
```

### Force reload

If Fleet is stuck:

```bash
# Delete and recreate GitRepo
kubectl delete gitrepo iqgeo-platform -n fleet-local
kubectl apply -f fleet-gitrepo.yaml
```
