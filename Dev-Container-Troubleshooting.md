# Dev Container Troubleshooting

Known issues when building or starting the dev containers, and how to work around them.

-   [Build fails with `additional privileges requested: pass "--allow=fs.read=..."`](#build-fails-with-additional-privileges-requested-pass---allowfsread)

## Build fails with `additional privileges requested: pass "--allow=fs.read=..."`

### Symptoms

"Dev Containers: Reopen in Container" or "Rebuild Container" fails shortly after starting, with an error like:

```
additional privileges requested: pass "--allow=fs.read=/tmp/devcontainercli-<user>/container-features/<version>/Dockerfile-with-features" to grant requested privileges

Error: Command failed: docker compose --project-name <project> -f .../.devcontainer/docker-compose.yml -f /tmp/devcontainercli-<user>/docker-compose/docker-compose.devcontainer.build-<id>.yml build iqgeo
```

### Cause

Docker Buildx v0.37.2 and later enforce filesystem entitlements on Docker Compose builds. The Dev Containers extension always generates a `Dockerfile-with-features` in a temporary folder outside the build context. Docker Compose (up to and including v5.6.1) doesn't grant Buildx read access to it, so the build is refused.

This is a Docker Compose bug, not a problem with the project's dev container configuration:

-   Issue: [docker/compose#14285](https://github.com/docker/compose/issues/14285)
-   Fix: [docker/compose#14325](https://github.com/docker/compose/pull/14325)
-   Dev Containers CLI tracking issue: [devcontainers/cli#1320](https://github.com/devcontainers/cli/issues/1320)

To check your versions, run `docker buildx version` and `docker compose version`.

### Solution

Upgrade Docker Compose (or Docker Desktop) to a release that includes [docker/compose#14325](https://github.com/docker/compose/pull/14325).

### Workaround

Until a fixed Docker Compose release is available, disable the Buildx filesystem entitlement check by setting `BUILDX_BAKE_ENTITLEMENTS_FS=0` in the environment of the machine that runs Docker.

Adding the variable to `.devcontainer/.env` doesn't work, because Docker Compose doesn't pass those values to Buildx.

#### Local dev container

1. Set the variable:
    - **macOS/Linux**: add `export BUILDX_BAKE_ENTITLEMENTS_FS=0` to your shell profile (e.g. `~/.zshrc` or `~/.bashrc`)
    - **Windows**: run `setx BUILDX_BAKE_ENTITLEMENTS_FS 0`
2. Fully quit and restart VS Code
3. Rebuild the dev container

#### Remote host dev container

The variable must be set on the remote host, not your local machine.

1. Add `export BUILDX_BAKE_ENTITLEMENTS_FS=0` to the remote user's shell profile (e.g. `~/.bashrc` or `~/.profile`)
2. Restart the VS Code server so it picks up the new environment, by running the VS Code command "Remote-SSH: Kill VS Code Server on Host..." and reconnecting
3. Rebuild the dev container

Remove the variable once Docker Compose has been upgraded to a version that includes the fix.
