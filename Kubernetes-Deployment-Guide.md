This guide describes how to deploy an IQGeo Platform-based project to a Kubernetes cluster.

## Contents

- [Project setup and configuration](#project-setup-and-configuration)
- [Prerequisites](#prerequisites)
- [Configuration for all Kubernetes deployments](#configuration-for-all-kubernetes-deployments)
- [Deployment methods](#deployment-methods)
- [Command line (Helm and kubectl)](#command-line-helm-and-kubectl)
- [Troubleshooting](#troubleshooting)

## Project setup and configuration
All deployments start with project configuration as described in the project template README file: [Configure the project](https://github.com/IQGeo/utils-project-template/blob/master/README.md#configure-the-project). 


## Prerequisites

- Kubernetes cluster (version 1.20+)
- Project container images available either:
  - In your project registry (for production/test environments)
  - Built locally (for Minikube) - See [Build the images](https://github.com/IQGeo/utils-project-template/blob/master/deployment/README.md#step-4-build-the-images)

## Configuration for all Kubernetes deployments

1. The application uses a `values.yaml` file for configuration. This file is generated from values in `.iqgeorc.jsonc` as described in the project README file:  [Configure the project](https://github.com/IQGeo/utils-project-template/blob/master/README.md#configure-the-project).

2. **Image configuration - IQGeo prefix model**: The Helm chart v3.0+ uses a custom prefix-based image naming approach. Unlike previous versions where you specify image repositories explicitly for each component, IQGeo's new template requires:
   - `global.imagePrefix`: Your project/organization identifier (for example, `myproject`)
   - `image.projectRegistry`: Your container registry path (for example, `harbor.delivery.iqgeo.cloud/myproject`)
   - `image.tag`: Version tag (for example, `7.2.4`)
   
   The chart combines these to construct image names: `{projectRegistry}/iqgeo-{imagePrefix}-{component}:{tag}`. This pattern applies consistently across all components in the template. See [Helm Chart v3.0 Upgrade Guide](Helm-Chart-v3-Upgrade-Guide#4-image-configuration-iqgeo-prefix-based-model) for a detailed explanation and examples.

3. For different environments, create separate `values-<env>.yaml` files (qa, staging, production) and specify them during deployment.

>  **Tip:** If you need to define additional configuration options, you can see the full list of available values in the Helm chart:
```bash
# Production chart
helm show values oci://harbor.delivery.iqgeo.cloud/helm/iqgeo-platform

# Development chart (with subcharts)
helm show values oci://harbor.delivery.iqgeo.cloud/helm/iqgeo-platform-dev
```

---

## Deployment methods

Once configuration is complete, follow the steps for your deployment method:

- [Command line (Helm and kubectl)](#command-line-helm-and-kubectl) - Standard Helm deployment using command-line interface (CLI) tools (described on this page)
- [Minikube guide for testing deployments](Minikube-Setup-for-Testing-Deployments) - Local testing and development on Minikube
- [Rancher UI deployment guide](Rancher-UI-Deployment-Guide) - Web-based deployment using Rancher interface
- [Rancher Fleet deployment guide](Rancher-Fleet-Deployment-Guide) - GitOps/infrastructure-as-code continuous delivery using Rancher Fleet

---

## Command line (Helm and kubectl)

### Additional prerequisites for CLI

- Helm 3.x installed
- kubectl configured and connected to your cluster

### Step 1: Set up the namespace

Create and configure your deployment namespace:
```bash
# Replace <namespace> with your target namespace (for example, dev, staging, production)
kubectl create namespace <namespace> --dry-run=client -o yaml | kubectl apply -f -
kubectl config set-context --current --namespace=<namespace>
```

### Step 2: Create required secrets

Create Kubernetes secrets for:
- **Container registry access** (`container-registry`)—for pulling images 
- **Database credentials** (`db-credentials`)—for database connection
- **OIDC client secret** (`oidc-client-secret`)—if OIDC authentication is enabled
- **External (cloud) file storage:**—(Platform versions 7.5 and later) If using external file storage, Enterprise customers must create secrets for their storage providers. The secrets have a different structure that depends on the provider. See the [Setup examples](#setup-examples) section for details about each provider's format.
  - `platform-s3-credentials`—for Amazon S3 
  - `platform-gcp-bucket-credentials`—for Google Cloud Platform (GCP)
  - `platform-azure-credentials`—for Microsoft Azure (**Available for early access/evaluation only**)

#### Setup examples
```bash
# Container registry access
kubectl create secret docker-registry container-registry \
  --docker-server=harbor.delivery.iqgeo.cloud \
  --docker-username=<username> \
  --docker-password=<password>

# Database credentials
kubectl create secret generic db-credentials \
  --from-literal=username=<db-username> \
  --from-literal=password=<db-password>

# OIDC client secret
kubectl create secret generic oidc-client-secret \
  --from-literal=oidc-client-secret=<your-oidc-client-secret>

# S3 cloud storage secret (Platform versions 7.5 and later)
kubectl create secret generic platform-s3-credentials
  --from-literal=AWS_S3_BUCKET_NAME=my-bucket \
  --from-literal=AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE \
  --from-literal=AWS_SECRET_ACCESS_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY \
  --from-literal=AWS_DEFAULT_REGION=us-east-1

# GCP cloud storage secret (Platform versions 7.5 and later)
kubectl create secret generic platform-gcp-bucket-credentials \
  --from-file=CREDENTIALS_JSON=/path/to/service-account-key.json

# Azure cloud storage secret (Platform version 7.5, available for early access/evaluation only)
kubectl create secret generic platform-azure-credentials \
  --from-literal=AZURE_STORAGE_ACCOUNT=myaccount \
  --from-literal=AZURE_STORAGE_ACCESS_KEY=myaccesskey \
  --from-literal=AZURE_STORAGE_CONTAINER_NAME=mycontainer



```

### Step 3: Deploy the application

```bash
# Log in to Harbor
helm registry login harbor.delivery.iqgeo.cloud

# Deploy production version (excludes PostgreSQL and Keycloak subcharts)
helm upgrade --install iqgeo oci://harbor.delivery.iqgeo.cloud/helm/iqgeo-platform -f ./deployment/values-qa.yaml

# Deploy development version with subcharts (for testing/Minikube setup)
helm upgrade --install iqgeo oci://harbor.delivery.iqgeo.cloud/helm/iqgeo-platform-dev --devel -f ./deployment/values.yaml
```

### Step 4: Verify the deployment

```bash
# Check pod status
kubectl get pods -w

# Check services
kubectl get services

# Check ingress (if configured)
kubectl get ingress

# View logs
kubectl logs -l app.kubernetes.io/name=iqgeo-platform -f
```

## Troubleshooting

### Pods not starting

```bash
# Check pod events and logs
kubectl describe pod <pod-name>
kubectl logs <pod-name> -c <container-name>

# Check resource constraints
kubectl top nodes
kubectl top pods
```

### Image pull errors

```bash
# Verify registry credentials
kubectl get secrets
kubectl describe secret <registry-secret-name>

# Check if images exist and are accessible
docker pull <image-name>
```

### Ingress issues

1. Verify ingress controller is deployed and healthy.
2. Check DNS records point to load balancer.
3. Validate SSL/TLS certificates.
4. Review ingress class configurations.

### Network connectivity

```bash
# Test pod-to-pod communication
kubectl exec -it <pod-name> -- ping <target-pod-ip>

# Test external connectivity
kubectl exec -it <pod-name> -- curl -I https://google.com

# Check service endpoints
kubectl get endpoints
```

### Database connection issues

```bash
# Check database pod logs
kubectl logs -l app=postgis

# Test database connectivity from app pod
kubectl exec -it <app-pod> -- pg_isready -h <db-host> -p 5432

# Verify database secrets
kubectl get secrets | grep postgres
```

### Resource issues

```bash
# Check cluster resource usage
kubectl describe nodes

# Check pod resource requests vs actual usage
kubectl top pods --containers

# Review resource quotas (if configured)
kubectl describe resourcequota
```