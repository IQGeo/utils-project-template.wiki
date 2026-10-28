Welcome to the utils-project-template wiki!

# Template repo for an IQGeo project/product/module

This template provides a starting point for creating a new IQGeo project/product/module.
It includes the following:

-   Development environment
    -   dev container definitions
    -   VSCode tasks, settings and recommended extensions.
-   Deployment configuration
    -   container image definitions optimised for deployment
    -   example docker-compose and instructions to build and run deployment docker containers
    -   Kubernetes Helm deployment guides

## Contents
- [Template repo for an IQGeo project/product/module](#template-repo-for-an-iqgeo-projectproductmodule)
  - [Contents](#contents)
  - [Deployment Guide](#deployment-guide)
  - [Kubernetes Deployment Guides](#kubernetes-deployment-guides)
  - [Containers on Windows](#containers-on-windows)
  - [Dev Container Troubleshooting](#dev-container-troubleshooting)
  - [Module dependencies](#module-dependencies)
  - [Module deployments](#module-deployments)
  - [Additional Development Workflows](#additional-development-workflows)
  - [Key Concepts](#key-concepts)
    - [Image Prefix Model (IQGeo v3.0+ Custom Pattern)](#image-prefix-model-iqgeo-v30-custom-pattern)

## Deployment Guide
This guide describes the steps common to all deployments. It also explains how to build Docker images and use Docker Compose for local development and testing. 

[Deployment Guide](https://github.com/IQGeo/utils-project-template/blob/main/deployment/README.md)

## Kubernetes Deployment Guides
For deploying the IQGeo Platform on Kubernetes:
* [Kubernetes Deployment Guide](Kubernetes-Deployment-Guide) - Main deployment guide with configuration and CLI deployment
* [Minikube Setup for Testing](Minikube-Setup-for-Testing-Deployments) - Local testing and development setup
* [Rancher UI Deployment Guide](Rancher-UI-Deployment-Guide) - Web-based deployment using Rancher interface


## Containers on Windows
For details on developing with containers on Windows, follow the instructions in the following document:
[Developing with Containers on Windows](Developing-with-containers-on-Windows)

## Dev Container Troubleshooting
For known issues when building or starting the dev containers, and their workarounds, see the following document:
[Dev Container Troubleshooting](Dev-Container-Troubleshooting)


## Module dependencies
For details on module dependencies and versions, follow the instructions in the following document:
[Module dependencies](Module-dependencies)

## Module deployments
For details on modules with extra instructions, follow the documents below:
* [PIA Interface](Module-Deployments-PIA-Interface)
* Notification Manager
  * [Centrifugo Deployment Guide](Centrifugo-Deployment-Guide) - Deploy Centrifugo real-time messaging alongside the IQGeo Platform (external/standalone for production, internal subchart for dev/staging)
* Orchestration Manager
  * [OpenBao Subchart Deployment Guide](OpenBao-Subchart-Deployment-Guide) - Deploy OpenBao bundled with IQGeo as a Helm subchart (dev, AWS KMS prod, Shamir prod)
  * [Standalone OpenBao Deployment](https://github.com/IQGeo/utils-helm-iqgeo-openbao#readme) - Deploy a standalone OpenBao cluster (dev + AWS KMS production examples in [`examples/`](https://github.com/IQGeo/utils-helm-iqgeo-openbao/tree/main/examples))
  * [Temporal On-Prem Deployment Guide](Temporal-On-Prem-Deployment-Guide) - Deploy the Temporal stack (server, tenant-controller, om-worker) on-prem in a single cluster with internal services and native Kubernetes auth

## Copilot CLI
For setting up GitHub Copilot CLI authentication in the dev container:
* [Copilot CLI Setup](Copilot-CLI-Setup) - Generate a fine-grained PAT and configure the dev container

## Additional Development Workflows
For details on additional development workflows, see the following document:
* [Additional Development Workflows](Additional-Development-Workflows)

## Key Concepts

### Image Prefix Model (IQGeo v3.0+ Custom Pattern)

IQGeo's Helm chart v3.0+ uses a custom **prefix-based image naming pattern** to simplify container image configuration.

**Previous Helm approach**: Explicitly specify image repositories for each component.
```yaml
image:
  repository: harbor.../iqgeo-appserver:7.2.4
```

**IQGeo custom prefix approach**: Provide a project identifier; chart automatically constructs image names.
```yaml
global:
  imagePrefix: myproject
image:
  projectRegistry: harbor.../myproject
  tag: 7.2.4
```
The system constructs names as: `{projectRegistry}/iqgeo-{imagePrefix}-{component}:{tag}`

**Understanding the Model**:
- `imagePrefix`: Your project/organization identifier (for example, `myproject`, `acme-corp`)
- `projectRegistry`: Where your images are stored in your container registry
- `tag`: Version applied to all components

**Example**: With `imagePrefix: myproject`, `projectRegistry: harbor.delivery.iqgeo.cloud/myproject`, and `tag: 7.2.4`, the appserver image becomes: `harbor.delivery.iqgeo.cloud/myproject/iqgeo-myproject-appserver:7.2.4`

**Benefits**:
- Single version control point (update tag once, all components update)
- Reduced configuration errors
- Clear, consistent naming for all project images
- Simpler upgrades and maintenance

> **Note:** Instead of managing individual image paths, you're defining a project context that the template applies systematically.

For more information, see the [Helm Chart v3.0 Upgrade Guide](Helm-Chart-v3-Upgrade-Guide#4-image-configuration-iqgeo-prefix-based-model).