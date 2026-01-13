This guide covers deploying the IQGeo Platform using the Rancher UI instead of command-line tools.


## Prerequisites

- [Kubernetes configuration](Kubernetes-Deployment-Guide#configuration-for-all-kubernetes-deployments) completed
- Access to Rancher cluster management interface
- Target Kubernetes cluster connected to Rancher
- Container registry credentials (Harbor)

## Deployment steps

### Step 1: Create namespace

1. Navigate to your cluster in Rancher. In the upper left corner, from the action menu, click **Cluster Management**.
1. For the cluster you want to deploy to, click **Explore**.
1. Go to **Cluster** → **Projects/Namespaces**.
1. For the project that you want to deploy to, click **Create Namespace**.
1. Enter a name (for example, `production`, `staging`, `dev`).
1. (Optional) Enter a **Description**.
1. Click **Create**.

### Step 2: Create required secrets

In Rancher, navigate to your namespace and go to **Storage** → **Secrets**.

#### Container registry secret

1. Click **Create**.
1. Click **Registry** (or **Docker Registry**).
1. Enter the:
   - **Name**: `container-registry`
   - **Registry Domain Name**: `harbor.delivery.iqgeo.cloud`
   - **Username**: Your Harbor username
   - **Password**: Your Harbor password.
1. Click **Create**.

#### Database credentials secret

1. Click **Create**.
1. Click **Opaque**.
1. Enter the **Name**: `db-credentials`.
1. In the **Data** section:
   - Enter **Key**: `username` and **Value**: your database username.
   - Click **Add**.
   - Enter **Key**: `password` and **Value**: your database password.
1. Click **Create**.

#### OIDC client secret

1. Click **Create**.
1. Click **Opaque**.
1. Enter the **Name**: `oidc-client-secret` 
1. In the **Data** section, enter the:
   - **Key**: `oidc-client-secret`
   - **Value**: Your OIDC client secret value.
1. Click **Create**.

### Step 3: Add the Helm chart repository

> **Note**: This step is only required if you are adding IQGeo to your cluster for the first time and have not yet added the Helm chart. To check for the Helm chart, follow steps 1 and 2 in the section [Step 4: Deploy the application](#step-4-deploy-the-application).

1. Go to your cluster and navigate to **Apps**.
1. Go to **Repositories**.
1. Click **Create**.
1. Enter:
   - **Name**: `harbor-iqgeo`.
   - **Target**: OCI Repository
   - **Index URL**: `oci://harbor.delivery.iqgeo.cloud/helm`.
1. Select an authentication type and enter the credentials.
1. Click **Create**.

### Step 4: Deploy the application
 > **Tip**: If you already installed IQGeo and want to update (upgrade), follow the steps in the section [Update (upgrade) the deployment](#update-the-deployment).

1. Go to your cluster and navigate to **Apps** → **Charts**.
1. In the **Filter** field, search for `iqgeo-platform`.
1. Click on the `iqgeo-platform` chart.
1. Click **Install**.  
1. Configure:
   - **Namespace**: Select your target namespace.
   - **Name**: `iqgeo`.
1. Click **Next**.
1. Copy your `values-<env>.yaml` content into the YAML editor.
     - Or use **Edit as YAML** to paste the entire values file.
1. Click **Install**.

### Step 5: Verify deployment

#### Check pods

1. Navigate to your namespace.
1. Go to **Workload** → **Pods**.
1. Verify pods are in **Running** state.
1. Click on pods to view logs and details.

#### Check services

1. Go to **Service Discovery** → **Services**.
1. Verify services are created and have cluster IPs assigned.

#### Check ingress

1. Go to **Service Discovery** → **Ingress**.
1. Verify ingress rules are created.
1. Check the ingress host names resolve correctly.

#### View logs

1. Select a pod from **Workload** → **Pods**.
1. Click on the pod name.
1. Go to **Logs** tab to view container logs.

### Step 6: View chart values

To see all available values for the chart:

1. Go to **Apps** → **Installed Apps**.
1. Click on your `iqgeo` release.
1. Go to **Chart Values** or **Edit YAML** to see the rendered values.

## Update the deployment

1. Go to **Apps** → **Installed Apps**.
1. Find your `iqgeo` release.
1. Click **⋮** (menu) → **Edit**.
1. Update values in the YAML editor.
1. Click **Save** or **Upgrade**.

## Troubleshooting

### Viewing pod logs

1. **Workload** → **Pods**.
1. Select the problematic pod.
1. Go to **Logs** tab.
1. Use **Previous** to view logs from crashed containers.

### Checking events

1. Select a pod or workload.
1. Go to **Events** tab to see recent events.
1. Look for error messages or warnings.

### Inspecting secrets

1. Go to **Storage** → **Secrets**.
1. Click on the secret name to view its contents.
1. Verify values are correct (base64 decoded in Rancher).

### Checking resource status

1. Go to **Cluster** → **Nodes** to check node health.
1. Go to **Cluster** → **Namespaces** to check namespace quotas.
1. Use **Monitoring** for CPU/Memory usage graphs.

### Rolling updates

If you need to restart pods without changing configuration:

1. Go to **Workload** → **Deployments**.
1. Select the deployment.
1. Click **⋮** → **Roll Restart**.
1. Pods will restart one at a time.

## Multi-cluster deployments

To deploy to multiple clusters via Rancher:

1. Go to **Home** → **Local** (or select your cluster).
2. Switch between clusters using the dropdown at top-left.
3. Repeat deployment steps for each cluster.
4. Use the same values file to maintain consistency.
