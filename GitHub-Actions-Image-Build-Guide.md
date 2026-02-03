This guide covers setting up and using GitHub Actions to automatically build Docker deployment images for your IQGeo project.

## Contents

- [Prerequisites](#prerequisites)
- [Initial setup](#initial-setup)
- [Run the workflow](#run-the-workflow)
- [Troubleshooting](#troubleshooting)

## Prerequisites

- [Project configuration](https://github.com/IQGeo/utils-project-template/blob/master/README.md#configure-the-project) completed
- GitHub repository with your project code
- Harbor registry account at `harbor.delivery.iqgeo.cloud`
- Repository admin or write access to configure secrets and variables

## Initial setup

### Step 1: Configure Harbor registry access

1. Get your Harbor CLI secret:
   - Visit https://harbor.delivery.iqgeo.cloud.
   - Navigate to **User Profile** → **CLI secret**.
   - Copy your CLI secret (generate if needed).

2. Add GitHub secret:
   - Go to your repository **Settings** → **Secrets and variables** → **Actions**.
   - Click **New repository secret**.
   - Add `registry_password` with your Harbor CLI secret.

### Step 2: Configure repository variables

1. Go to **Settings** → **Secrets and variables** → **Actions** → **Variables** tab.
1. Click **New repository variable**.
1. Add the following:

   | Variable Name | Value | Notes |
   |---------------|-------|-------|
   | `registry_username` | Your Harbor username | Required |
   | `registry` | `harbor.delivery.iqgeo.cloud` | Optional, uses this as default |

### Step 3: Verify configuration

1. Check `.iqgeorc.jsonc` settings:
   ```jsonc
   {
     "prefix": "myproject",
     "deployment": {
       "project_registry": "harbor.delivery.iqgeo.cloud/customer_name/"
     },
     "platform": {
       "version": "7.4"
     }
   }
   ```

2. Right-click the `.iqgeorc.jsonc` file and run the command **IQGeo Update Project from iqgeorc.jsonc**. If you don't see the command, make sure that the IQGeo Utils VS Code extension is installed.

3. Verify `.github/workflows/build-deployment-images.yml` was updated:
   - `PROJECT_REGISTRY` matches your registry path
   - Image names use your project prefix
   - Default platform version matches your configuration

## Run the workflow

### Trigger a build

1. Go to your repository **Actions** tab.
1. Select **Build Deployment Images** from the left sidebar.
1. Click **Run workflow**.
1. Configure parameters:

   | Parameter | Description | Default |
   |-----------|-------------|---------|
   | `platform_version` | Platform version (e.g., 7.4, 7.5) | From `.iqgeorc.jsonc` |
   | `custom_version` | Override CalVer version (YYYY.MM.DD.BUILD format) | Auto-generated |
   | `push_images` | Push images to registry | `true` |

1. Click **Run workflow**.

### Monitor the build

1. Click on the workflow run to see progress.
1. The workflow builds three images:
   - `iqgeo-{prefix}-build` - Intermediate build image
   - `iqgeo-{prefix}-appserver` - Web server image
   - `iqgeo-{prefix}-tools` - Workers and cron jobs image
1. View logs by clicking on individual jobs.

### Build output

After successful build:
- Images are pushed to Harbor registry (if `push_images` is true)
- Multiple tags applied: version tag, build number, branch name, SHA
- Build summary displayed in Actions run summary page
- Uses CalVer versioning: `YYYY.MM.DD.BUILD` (e.g., `2026.02.02.15`)

## Troubleshooting

### Authentication failures

Verify Harbor credentials:
```bash
# Test Harbor access
docker login harbor.delivery.iqgeo.cloud
```

Check GitHub secrets and variables:
- `registry_password` secret is correct
- `registry_username` variable is set
- Harbor account has push permissions

### Build failures

Check build logs in the **Actions** tab for specific errors.

Verify configuration:
1. Platform version exists and base images are available
1. `.iqgeorc.jsonc` is properly configured
1. Test build locally:
   ```bash
   ./deployment/build_images.sh
   ```

### Wrong registry path or image names

1. Update `.iqgeorc.jsonc`:
   ```jsonc
   {
     "prefix": "correct-prefix",
     "deployment": {
       "project_registry": "harbor.delivery.iqgeo.cloud/customer_name/"
     }
   }
   ```
1. Run **IQGeo Update Project from iqgeorc.jsonc**.
1. Commit updated workflow file.
1. Trigger new build.

### Workflow not visible

1. Ensure `.github/workflows/build-deployment-images.yml` exists.
1. Check file is valid YAML.
1. Workflow may only appear after first run or after push to default branch.
