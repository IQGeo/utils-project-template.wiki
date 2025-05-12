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

# Developing with Electron

In order to facilitate faster development when working on the Electron app, a few features have been added to the project template. This includes a command to lauch the electron app referencing local build directories and commands to watch for updates and copy relevant files.

-   Before opening the app in a container, go to "Run and Debug" and run "Launch Electron". This will open the electron app locally in developer mode.
-   Select "Reopen in Container" to run the app in Docker.
-   If the app is not already watching and building, run the task "Build and Watch"
-   Run the task "Electron Watch"

As changes are made in the code base, the app will automatically be rebuilt and the bundles will be copied to the "native" directory, which is a volume and can be accessed by the host machine. When the Electron app was launched it was pointed to the "native" directory connected to the container. As that directory is updated by the container, those changes can be viewed once the Electrong app has been reloaded using "command + R".