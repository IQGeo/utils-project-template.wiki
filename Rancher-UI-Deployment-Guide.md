This guide covers deploying IQGeo using the Rancher UI instead of command-line tools.

## Contents

- [Prerequisites](#prerequisites)
- [Deployment steps](#deployment-steps)
- [Deployment updates](#deployment-updates)
- [Multi-cluster deployment](#multi-cluster-deployment)
- [Troubleshooting](#troubleshooting)

## Prerequisites

- [Project configuration](https://github.com/IQGeo/utils-project-template/blob/master/README.md#configure-the-project) completed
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

> **Note**: This step is only required if you are adding IQGeo to your cluster for the first time and haven't added the Helm chart yet. To check for the Helm chart, follow steps 1 and 2 in the section [Step 4: Deploy the application](#step-4-deploy-the-application).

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
> **Tip**: If you already installed IQGeo and want to update (upgrade) the application, follow the steps in the section [Deployment updates](#deployment-updates).

1. Go to your cluster and navigate to **Apps → Charts**.
1. In the **Filter** field, search for `iqgeo-platform`.
1. Click on the `iqgeo-platform` chart.
1. Click **Install**.  
1. Configure:
   - **Namespace**: Select your target namespace.
   - **Name**: `iqgeo`.
1. Click **Next**.
1. The installation form will present configuration options. Fill in the required fields for your environment.
1. Click **Install**.

**For advanced customization or environment-specific overrides:**

If you have environment-specific values (e.g., `values-prod.yaml`) that you want to use:

1. Before clicking **Install** in step 7 above, click **Edit as YAML**.
1. The YAML editor will show the merged configuration. You can add or modify values here as needed.
1. Keep changes to only the values you actually need to override—avoid pasting the entire default values file.
1. Click **Install**.

**Storing your configuration**

Keep your environment-specific values in a separate Git repository (not with the chart) under version control:
```
your-org/iqgeo-config/
├── values-prod.yaml
├── values-staging.yaml
└── values-dev.yaml
```

This allows you to:
- Track all configuration changes in Git
- Document environment-specific settings
- Implement proper change management and reviews
- Reproduce deployments consistently

### Step 5: Verify deployment

#### Check pods

1. Navigate to your namespace (**Cluster → Projects/Namespaces**).
1. Go to **Workload → Pods**.
1. Verify pods are in the **Running** state.
1. Click a pod to [view details and logs](#view-pod-logs) for that pod.

#### Check services

1. Go to **Service Discovery → Services**.
1. Verify services are **Active** and of type **Cluster IP** assigned.

#### Check ingress

1. Go to **Service Discovery → Ingresses**.
1. Verify ingress rules are created and **Active**.
1. Check that the ingress host names resolve correctly (click to check these).

### Step 6: View chart values <!--Why would I want to do this?-->

To see all available values for the chart:

1. Go to **Apps → Installed Apps**.
1. Click your `iqgeo` app.
1. Click **Values YAML** to see the rendered values.

## Deployment updates

1. Go to **Apps → Installed Apps**.
1. Click your `iqgeo` app.
1. Click **⋮ → Edit/Upgrade**.
1. Click **Next**.
1. Click **Edit YAML** and copy your `values-<env>.yaml` content into the YAML editor.
1. To check your changes, click **Compare Changes**.
1. Click **Update**.

## Multi-cluster deployment

To deploy to multiple clusters, repeat the [deployment steps](#deployment-steps) for each cluster. To switch between clusters, use the dropdown at top-left.
> **Note**: Use the same values file to maintain consistency.

## Troubleshooting

### View pod logs

1. **Workload** → **Pods**.
1. Select the problematic pod.
1. Click **⋮ → View Logs**.
1. Select **Use Previous Container** to view logs from crashed containers.

### Check events

1. Click a pod or workload.
1. Click **Recent Events** to see a list of recent events.
1. Look for error messages or warnings.

### Inspect secrets

1. Go to **Storage → Secrets**.
1. Click on the secret name to view its contents.
1. Verify values are correct (base64 decoded in Rancher). Use the options at the top right to show or hide sensitive values.

### Check resource status

1. Go to **Cluster → Nodes** to check node health.
1. Go to **Cluster → Projects/Namespaces → `<your-namespace>` → Config** to check container resource limits. To change the limits, click **⋮ → Edit Config**.
1. To view CPU/Memory usage graphs, go to **Monitoring** and click a graph type.<!--None of these are available to me, but I see some there-->

### Restart pods (rolling updates)

If you need to restart pods without changing configuration:

1. Go to **Workloads → Deployments**.
1. Click the deployment.
1. Click **⋮ → Redeploy**.<!--Luís, this is the only option available from the menu, I didn't see anything about a rolling restart in the UI, but there is a CLI way to do that. Should we document the command line?-->
  
   Pods restart one at a time.

