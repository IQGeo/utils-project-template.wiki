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
- [Deployment Guide](#deployment-guide)
- [Kubernetes Deployment Guides](#kubernetes-deployment-guides)
- [Containers on Windows](#containers-on-windows)
- [Module dependencies](#module-dependencies)
- [Module deployments](#module-deployments)
- [Additional Development Workflows](#additional-development-workflows)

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


## Module dependencies
For details on module dependencies and versions, follow the instructions in the following document:
[Module dependencies](Module-dependencies)

## Module deployments
For details on modules with extra instructions, follow the documents below:
* [PIA Interface](Module-Deployments-PIA-Interface)

## Additional Development Workflows
For details on additional development workflows, see the following document:
* [Additional Development Workflows](Additional-Development-Workflows)