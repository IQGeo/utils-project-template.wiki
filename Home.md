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


## Containers on Windows
For details on developing with containers on Windows, follow the instructions in the following document:
[Developing with Containers on Windows](Developing-with-containers-on-Windows)


## Module dependencies
For details on module dependencies and versions, follow the instructions in the following document:
[Module dependencies](Module-dependencies)

## Module deployments
For details on modules with extra instructions, follow the documents below:
* [PIA Interface](Module-Deployments-PIA-Interface)

# Additional Development Workflows
Linking to Anywhere Electron App for Testing
To streamline development, the project template includes support for running the Anywhere Electron app against local builds with live updates.

## Steps
- Outside the dev container, go to Run and Debug and run Launch Anywhere. This starts the Electron app locally in developer mode.
- When launching Anywhere for the first time, you’ll be prompted to create and download an initial extract. Complete this step before continuing.
- In VS Code, select Reopen in Container to enter the dev container.
- Inside the container, run the Electron Watch task from the command palette.

Note: Build and Watch starts automatically when the container launches.
The native directory is a shared volume between the container and host. As files are rebuilt and copied to this directory, the Electron app (launched earlier) will reflect the changes. Use Cmd + R in the Anywhere app to reload and view updates.