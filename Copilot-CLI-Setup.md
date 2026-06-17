# Copilot CLI Setup

GitHub Copilot CLI is integrated into the IQGeo dev container, providing AI-assisted development directly in your terminal. To authenticate, you need a GitHub Personal Access Token (PAT) with the minimum required permissions.

## Prerequisites

- A GitHub account with an active [GitHub Copilot](https://github.com/features/copilot) subscription (Individual, Business, or Enterprise)

## Creating a Fine-Grained Personal Access Token

A fine-grained PAT lets you grant only the permissions Copilot CLI needs — no broader repository or organisation access is required.

#### Steps

1. Go to **GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens**  
   Direct link: https://github.com/settings/personal-access-tokens/new

2. Fill in the token details:
   - **Token name**: something descriptive, e.g. `IQGeo Dev Container - Copilot CLI`
   - **Expiration**: choose a duration appropriate for your team policy (90 days is a reasonable default)
   - **Resource owner**: your personal GitHub account (not an organisation)

3. Under **Permissions**, expand **User permissions** and set:
   | Permission | Access |
   |---|---|
   | Copilot requests | Read-only |

   > **Note:** No repository permissions are needed. Leave all repository and organisation permissions as *No access*.

4. Click **Generate token** and copy it immediately — it will not be shown again.

## Adding the Token to Your Dev Container

1. In your project's `.devcontainer/` folder, copy `.env.example` to `.env` (if you haven't already):
   ```shell
   cp .devcontainer/.env.example .devcontainer/.env
   ```

2. Open `.devcontainer/.env` and set the token value:
   ```
   COPILOT_GITHUB_TOKEN=github_pat_xxxxxxxxxxxxxxxxxxxx
   ```

3. The `.env` file is gitignored — your token will not be committed to the repository.

4. Reopen (or rebuild) the dev container. Copilot CLI will authenticate automatically on startup.

## Verifying the Setup

Inside the dev container, run:
```shell
gh copilot --version
```

If the token is valid you should see the Copilot CLI version without any authentication errors.
