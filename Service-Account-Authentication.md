# Service Account Authentication

Manage multiple Google Cloud identities securely without polluting your repository settings or environment.

## Table of Contents

- [Service Account Authentication](#service-account-authentication)
  - [Table of Contents](#table-of-contents)
  - [Overview](#overview)
  - [Zero-Pollution Architecture](#zero-pollution-architecture)
  - [Managing Service Accounts](#managing-service-accounts)
    - [1. Pasting JSON](#1-pasting-json)
    - [2. Importing a JSON File](#2-importing-a-json-file)
    - [Replacing or Removing a Credential](#replacing-or-removing-a-credential)
  - [Switching Between Accounts](#switching-between-accounts)
  - [Project ID Overrides](#project-id-overrides)
  - [Security \& Privacy](#security--privacy)

## Overview

While Application Default Credentials (ADC) via `gcloud auth` are convenient for individual development, Service Accounts are better for:

- **Ephemeral Environments**: Codespaces or DevContainers where installing the `gcloud` SDK is bloat.
- **Corporate Restrictions**: Environments where browser-based login is blocked.
- **Multi-Tenant Workflows**: Seamlessly switching between different clients' GCP environments.

## Zero-Pollution Architecture

The extension uses a "Zero-Pollution" strategy for authentication. Your authentication choices (which key you are using and the keys themselves) are **never** stored in `settings.json` or committed to your repository.

- **Secrets**: Stored in VS Code's encrypted storage.
- **Selections**: Stored in your local VS Code workspace database.
- **Fallback**: If a selected key is missing, the extension warns and falls back to ADC.

## Managing Service Accounts

### 1. Pasting JSON

This is the most secure method as it keeps the key content within VS Code's encrypted secret store.

1. Run the command: `Google Agent Platform: Paste Service Account JSON Key`
2. Paste the full content of your Google Cloud JSON key.
3. Provide a friendly name (e.g., `Client-A`).
4. The key is now saved globally and activated for the current workspace.

### 2. Importing a JSON File

If the key is already available as a file:

1. Run the command: `Google Agent Platform: Import Service Account JSON File`
2. Select your JSON key file using the native file picker.
3. Provide a friendly name.
4. The validated JSON content is copied into VS Code `SecretStorage` and activated for the current workspace.

The import is a snapshot: the original URI/path is not retained, and deleting or editing the source file does not change the stored credential. Re-import the file to pick up later changes. Because the picker and reader use VS Code URIs, the selected file can come from any filesystem exposed by the active VS Code window.

### Replacing or Removing a Credential

- To update a stored key, import or paste it again with the same friendly name and confirm **Replace**.
- To delete a key, run `Google Agent Platform: Remove Stored Service Account`, select it, and confirm **Remove**.
- Removing the active key switches that workspace to ADC. Removing an inactive key leaves the current authentication unchanged.

## Switching Between Accounts

You can switch between stored Service Accounts or return to default ADC at any time:

1. Run the command: `Google Agent Platform: Select Authentication Method`
2. Pick a named secret, import a JSON file, remove a stored credential, or select default credentials.
3. To stop using a service account and return to default ADC, run `Google Agent Platform: Clear Authentication Method (Use ADC)` or select `Use Default Credentials (gcloud login)` from the list.

The [Status Bar](Usage-&-Billing#status-bar-indicators) will update its icon to reflect your current authentication method.

## Project ID Overrides

The configured `vertexAiChat.projectId` setting is the source of truth for discovery, inference, and billing. The extension does not silently replace it with the `project_id` embedded in a Service Account key or with the active `gcloud` project.

- Use a **workspace setting** when each repository should bill a different project.
- Use a **user setting** when the same project should apply across workspaces.
- If the Service Account's home project differs from the configured project, the extension warns but continues so valid cross-project IAM access can work.

The active Project ID and its configuration source (e.g., "Workspace Setting", "Global Setting") are visible in the [Status Bar tooltip](Usage-&-Billing#status-bar-indicators).

This allows one Service Account to access multiple configured projects when it has the required IAM permissions in each target project.

## Security & Privacy

- **No Settings Pollution**: Two developers can use different named credentials for the same repository without exposing authentication choices in tracked settings.
- **Encrypted Storage**: Keys pasted or imported into the extension are stored through VS Code's `SecretStorage` API.
- **No Persistent Source Path**: File imports do not retain a local or remote filesystem path.
- **Offline Identity**: When using a Service Account, the extension extracts your identity (`client_email`) locally, making the extension start up faster by avoiding external shell commands.
