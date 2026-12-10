# Quick Start

Get started quickly with Vertex AI models in VS Code.

## Table of Contents
- [Quick Start](#quick-start)
  - [Table of Contents](#table-of-contents)
  - [1. Install the extension](#1-install-the-extension)
  - [2. Authenticate with Google Cloud](#2-authenticate-with-google-cloud)
    - [Option A: Standard Credentials (ADC)](#option-a-standard-credentials-adc)
    - [Option B: Service Accounts (Recommended for Teams)](#option-b-service-accounts-recommended-for-teams)
    - [Remote SSH, Dev Containers, and Codespaces](#remote-ssh-dev-containers-and-codespaces)
  - [3. Enable Vertex AI](#3-enable-vertex-ai)
  - [4. Set your GCP Project ID in VS Code](#4-set-your-gcp-project-id-in-vs-code)
  - [5. Open the Chat panel](#5-open-the-chat-panel)
  - [6. Refresh models manually (optional)](#6-refresh-models-manually-optional)
  - [7. Open usage and billing dashboard](#7-open-usage-and-billing-dashboard)

## 1. Install the extension

Install **Vertex AI Models Chat Provider** from the VS Code Marketplace.

## 2. Authenticate with Google Cloud

This extension supports two authentication methods:

### Option A: Standard Credentials (ADC)
Uses your local `gcloud` identity. Run:

```bash
gcloud auth application-default login
```

### Option B: Service Accounts
Use a JSON key without installing the `gcloud` SDK:
1. Run `Google Agent Platform: Paste Service Account JSON Key` and paste the JSON, or run `Google Agent Platform: Import Service Account JSON File` and select it.
2. Give the credential a friendly name.

Selected files are validated and imported into VS Code `SecretStorage`. The source path is not retained, so later edits to the file require re-importing it. Importing under the same friendly name offers to replace the stored credential.

See [Service Account Authentication](Service-Account-Authentication) for details.

### Remote SSH, Dev Containers, and Codespaces

Install the extension locally in a remote VS Code window when you want it to use ADC from your client machine. The remote environment does not need `gcloud` installed. If credentials expire, choose **Login with local gcloud**; after successful login the extension refreshes the model list automatically.

You can instead install the extension in the remote workspace host. In that placement, ADC and `gcloud` are resolved on the remote machine.

## 3. Enable Vertex AI

In the Google Cloud Console, make sure the following are configured for your project:

- **Vertex AI API** enabled (`aiplatform.googleapis.com`)
- Your account has the **Vertex AI User** role (`roles/aiplatform.user`)
- Anthropic Claude models are enabled via the **Vertex AI Model Garden** if you plan to use them

## 4. Set your GCP Project ID in VS Code

Open VS Code Settings and set:

```json
{
  "vertexAiChat.projectId": "YOUR_PROJECT_ID"
}
```

Use a workspace-level setting in `.vscode/settings.json` if you want different workspaces to use different projects.

## 5. Open the Chat panel

Open the VS Code Chat panel and select the **Google Cloud Vertex AI** provider.

Once your project is configured, the extension automatically discovers available models in your Google Cloud project and region.

> **Warning (Copilot SDK in multi-window VS Code):** If you use **Copilot SDK** instead of **Local** chat mode while multiple VS Code windows are open, requests may be routed through another window's Extension Host (applying its workspace overrides and writing logs there). Prefer **Local** chat mode when working across multiple windows with different projects or settings. See [Multi-window VS Code behavior with Copilot SDK](Diagnostics-&-Troubleshooting#multi-window-vs-code-behavior-with-copilot-sdk).

## 6. Refresh models manually (optional)

If you update model access or project permissions, run the command:

- `Google Agent Platform: Refresh Models`

## 7. Open usage and billing dashboard

Open the built-in dashboard by clicking the cost status bar item in VS Code.

This gives you local cost estimates and token usage details for your current session.
