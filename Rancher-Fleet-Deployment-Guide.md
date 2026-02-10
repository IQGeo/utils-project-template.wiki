This guide covers deploying IQGeo using Rancher Continuous Delivery (Fleet) for GitOps/infrastructure-as-code deployments.

## Contents

- [Prerequisites](#prerequisites)
- [Repository setup](#repository-setup)
- [Deploy via Rancher UI](#deploy-via-rancher-ui)
- [Deploy via GitRepo YAML](#deploy-via-gitrepo-yaml)
- [Manage deployments](#manage-deployments)
- [Multi-environment setup](#multi-environment-setup)
- [Troubleshooting](#troubleshooting)

## Prerequisites

- [Project configuration](https://github.com/IQGeo/utils-project-template/blob/master/README.md#configure-the-project) completed
- [Kubernetes configuration](Kubernetes-Deployment-Guide#configuration-for-all-kubernetes-deployments) completed
- Rancher Server with Fleet installed (pre-installed in Rancher 2.5+)
- Kubernetes clusters registered with Rancher
- Git repository containing your project
- Container images built and pushed to registry (see [GitHub Actions Image Build Guide](GitHub-Actions-Image-Build-Guide))
- Rancher cluster access with GitRepo creation permissions
- Target namespace created and required secrets in place (see [Step 1: Create namespace](Rancher-UI-Deployment-Guide#step-1-create-namespace) and [Step 2: Create required secrets](Rancher-UI-Deployment-Guide#step-2-create-required-secrets))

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

Create a values file for each environment you want to deploy to, for example, `values-dev.yaml`, `values-staging.yaml`, `values-prod.yaml`.

### Step 2: Create fleet.yaml

Create or verify `deployment/fleet.yaml`:

```yaml
namespace: iqgeo

helm:
  chart: oci://harbor.delivery.iqgeo.cloud/helm/iqgeo-platform-dev
  #version: 3.0.2
  valuesFiles:
    - values.yaml

# targetCustomizations:
# - name: production
#   clusterSelector:
#     matchLabels:
#       env: production
#   helm:
#     valuesFiles:
#       - values.yaml
#       - values-prod.yaml
```

Add `targetCustomizations` entries for other environments (staging, dev) as needed.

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
   - SSH: `git@github.com:your-org/your-project.git`
1. Enter **Branch**: `main` (or your deployment branch).
1. Configure **Git Authentication**, select "Create a SSH key secret":
   - Create a SSH key pair for use with GitHub.
   - Create a Deploy Key in GitHub for your repository with the public key.
   - Set the public and private keys to create the secret in Rancher.
1. Configure **Helm Authentication**:
   - Select "Create a HTTP basic auth secret".
   - Enter the Harbor registry credentials.
1. Enter **Paths**: `deployment`.
1. Click **Next** to go to Step 2.
1. Under **Deploy With**:
   - Enter the **Target namespace**.
1. Click **Create**.

### Step 4: Monitor deployment

1. View deployment status in the **Git Repos** list.
1. Click the GitRepo name to see detailed status.
1. Check individual cluster deployments.

## Manage deployments

### View deployment status

**Rancher UI:**
- Navigate to **Continuous Delivery** → **Git Repos**.
- Find your GitRepo and view status indicators.

**kubectl:**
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

**Rancher UI:**
- Click **Force Update** on the GitRepo.

**kubectl:**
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

View deployment logs in Rancher UI:
1. In Rancher, go to **Cluster Explorer** for the target cluster.
1. Select the **fleet-local** namespace.
1. Go to **Workloads → Pods**.
1. Open the `fleet-agent` pod and click **View Logs**.
1. For application logs, switch to your deployment namespace and open the `appserver` pod logs.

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

### Values not applied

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
