This guide covers setting up the IQGeo Platform on Minikube for testing deployments locally.

## Contents

- [Prerequisites](#prerequisites)
- [Build and test images locally](#build-and-test-images-locally)
- [Deploy the application](#deploy-the-application)
- [Troubleshooting](#troubleshooting)
- [Common Minikube commands](#common-minikube-commands)

## Prerequisites

- [Kubernetes configuration](Kubernetes-Deployment-Guide#configuration-for-all-kubernetes-deployments) completed
- [Minikube installed](Installing-Minikube-for-local-testing-of-Kubernetes-deployments)
- Kubernetes cluster running via Minikube
- Helm 3.x installed
- kubectl configured and connected to your Minikube cluster

## Build and test images locally

You have two options for getting locally built images into Minikube:
- [Build directly in Minikube](#option-1-build-directly-in-minikube-faster)
- [Build externally and load into Minikube](#option-2-build-externally-and-load)

### Option 1: Build directly in Minikube (faster)

```bash
# Configure Docker to use Minikube's Docker daemon
eval $(minikube docker-env)

./deployment/build_images.sh

# Verify images are available in Minikube
minikube ssh -- docker images | grep iqgeo
```

- **Advantages**: Faster and immediately available in Minikube
- **Limitations**: Limited by Minikube VM memory constraints

### Option 2: Build externally and load

```bash
# Build images using your local Docker daemon (not Minikube's)
./deployment/build_images.sh

# Load the built images into Minikube
./deployment/helm/minikube/minikube_image_load.sh
```

- **Advantages**: No memory constraints
- **Limitations**: Requires additional image transfer step

## Deploy the application

### Step 1: Configure Minikube values

Use the example `values-minikube.yaml` file in the project template as a starting point (deployment/helm/minikube). Ensure `global.domain` is set to `iqgeo.localhost` in your values file.

**Image Configuration for local development:**
The Helm chart uses IQGeo's custom prefix-based image naming model. For locally built images on Minikube:
- Set `global.imagePrefix` to your project identifier (for example, `myproject`).
- **Omit `image.projectRegistry`** when using locally built images.
- The chart will use unqualified image names (names without a registry path) that Minikube resolves from its local Docker daemon.

**Example configuration:**
```yaml
global:
  imagePrefix: myproject
  domain: iqgeo.localhost

image:
  tag: "latest"
  # Do NOT set projectRegistry for local Minikube images
  # When projectRegistry is omitted, the prefix model generates unqualified names:
  # iqgeo-myproject-appserver:latest (instead of registry/iqgeo-myproject-appserver:latest)
```

This allows Minikube's Docker daemon to find images built locally via `./deployment/build_images.sh`. When you move to production deployments, you'll add `image.projectRegistry` to point to your actual container registry. <!--Luis, please check this paragraph.-->

### Step 2: Set up the namespace

```bash
kubectl create namespace default --dry-run=client -o yaml | kubectl apply -f -
kubectl config set-context --current --namespace=default
```

### Step 3: Deploy the application

```bash
# Deploy development version with PostgreSQL and Keycloak subcharts
helm upgrade --install iqgeo oci://harbor.delivery.iqgeo.cloud/helm/iqgeo-platform-dev --devel -f ./deployment/helm/minikube/values-minikube.yaml
```

### Step 4: Enable ingress access

```bash
# Enable LoadBalancer support
sudo minikube tunnel
```

The application will be accessible at `https://platform.iqgeo.localhost` or your configured ingress hostname.

### Step 5: Monitor the deployment

```bash
# View pod status
kubectl get pods -w

# Use Minikube's dashboard
minikube dashboard
```

## Troubleshooting

### Ingress issues

1. Ensure the ingress addon is enabled:
```bash
minikube addons list | grep ingress
```

2. Verify the tunnel is running:
```bash
sudo minikube tunnel
```

3. Check ingress controller pods:
```bash
kubectl get pods -n ingress-nginx
```

### Image issues

If pods fail to pull images:

```bash
# Verify images are loaded in Minikube
minikube image ls | grep iqgeo

# Check ImagePullBackOff errors
kubectl describe pod <pod-name>

# Rebuild and reload images
./deployment/build_images.sh
./deployment/helm/minikube_image_load.sh
```

### Debug pods

```bash
# Check pod events and logs
kubectl describe pod <pod-name>
kubectl logs <pod-name> -c <container-name>

# Check resource constraints
kubectl top nodes
kubectl top pods
```

## Common Minikube commands

```bash
# Start Minikube
minikube start

# Stop Minikube
minikube stop

# Delete Minikube cluster
minikube delete

# SSH into Minikube
minikube ssh

# View Minikube dashboard
minikube dashboard

# Check cluster status
minikube status
```
