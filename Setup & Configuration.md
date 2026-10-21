# Setup & Configuration

Configure the extension with your Google Cloud project and usage preferences.

## Table of Contents

- [Setup \& Configuration](#setup--configuration)
  - [Table of Contents](#table-of-contents)
  - [Key settings](#key-settings)
  - [Cost attribution labels](#cost-attribution-labels)
  - [Authentication Methods](#authentication-methods)
  - [Example workspace settings](#example-workspace-settings)
  - [Workspace vs global settings](#workspace-vs-global-settings)
  - [Automatic configuration migration](#automatic-configuration-migration)
  - [Custom Model Catalog](#custom-model-catalog)
  - [Retry behavior](#retry-behavior)
  - [Commit message prompt](#commit-message-prompt)
  - [Recommended settings](#recommended-settings)

## Key settings

All settings use the `vertexAiChat` namespace.

| Setting                                | Type      | Default | Description                                                                                                          |
| -------------------------------------- | --------- | ------- | -------------------------------------------------------------------------------------------------------------------- |
| `vertexAiChat.projectId`               | `string`  | `""`    | Required. The GCP Project ID used for Vertex AI authentication and model discovery. Can be set globally or per workspace. |
| `vertexAiChat.retryMaxDurationMinutes` | `integer` | `30`    | Maximum retry duration for transient API failures such as `429` or `503`.                                            |
| `vertexAiChat.enableUserLabel`         | `boolean` | `false` | Opt in to add a `vscode-vertex-ai-user` label to Gemini and Claude requests. A warning is shown if no valid value resolves. |
| `vertexAiChat.userLabelValue`          | `string`  | `""`    | Optional stable user identifier. If empty, derived from the active identity.                                         |
| `vertexAiChat.enableProjectLabel`      | `boolean` | `false` | Opt in to add a `vscode-vertex-ai-project` label to Gemini and Claude requests. A warning is shown if no valid value resolves. |
| `vertexAiChat.projectLabelValue`       | `string`  | `""`    | Optional stable project identifier. If empty, derived from the workspace name.                                       |
| `vertexAiChat.hideBillingWarning`      | `boolean` | `false` | Hide the estimated cost warning banner in the usage dashboard.                                                       |
| `vertexAiChat.commitMessagePrompt`     | `string`  | `""`    | Replace the default system prompt used to generate Git commit messages.                                               |

## Cost attribution labels

Labels are sent for Gemini and Anthropic Claude PayGo requests. Grok does not currently receive billing labels, and labels are not forwarded to Billing for Provisioned Throughput. Use `userLabelValue` and `projectLabelValue` for stable report dimensions; otherwise the extension derives values from the active identity and workspace.

Use non-sensitive, low-cardinality values. Google cautions that labels appear in billing exports and can stop being forwarded after too many distinct values. See [Google's request-label documentation](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/capabilities/add-labels-to-api-calls) and [Cost Attribution Labels](Cost-Attribution-Labels) for the full behavior.

## Authentication Methods

The extension supports three ways to authenticate, resolved in this order:

1. **Service Account Selection**: A private choice made via the `Google Agent Platform: Select Authentication Method` command.
2. **Environment Variable**: `GOOGLE_APPLICATION_CREDENTIALS` pointing to a key file.
3. **Application Default Credentials**: Standard `gcloud auth` login.

See [Quick Start](Quick-Start#2-authenticate-with-google-cloud) and [Service Account Authentication](Service-Account-Authentication) for more. If your machine connects to the internet through a corporate HTTP proxy or VPN (including `.pac` scripts), see [Using `gcloud` behind a corporate network proxy or VPN](Diagnostics-&-Troubleshooting#using-gcloud-behind-a-corporate-network-proxy-or-vpn).

Service Account JSON can be pasted or selected from a file. File selection imports a secure snapshot into VS Code `SecretStorage`; it does not create a long-lived link to the source path.

### Remote Extension Placement

The extension prefers the local/UI extension host but can also run in the workspace host. For Remote SSH, Dev Containers, or Codespaces:

- Install it locally to use ADC and `gcloud` from the client machine.
- Install it in the remote workspace when credentials intentionally live there.

The authentication recovery action indicates **Login with local gcloud** when it will run on the client. A successful login automatically refreshes model discovery.

## Example workspace settings

To keep billing tied to a specific project for a repository, use `.vscode/settings.json`:

```json
{
  "vertexAiChat.projectId": "my-gcp-project-id"
}
```

## Workspace vs global settings

- **Workspace settings** are useful when you switch between multiple projects or clients.
- **Global settings** are fine for a single development environment.

`vertexAiChat.userLabelValue`, `vertexAiChat.projectLabelValue`, and `vertexAiChat.commitMessagePrompt` are **resource-scoped**, so they can be overridden at the Workspace Folder level in multi-root workspaces. The other settings apply to the VS Code window and can be configured globally or for the workspace.

The extension automatically re-runs model discovery when `vertexAiChat.projectId` changes.

## Automatic configuration migration

If you previously used the older `vertexAnthropic` configuration namespace, the extension automatically migrates
`vertexAnthropic.projectId` and `vertexAnthropic.hideBillingWarning` into `vertexAiChat`.

## Custom Model Catalog

You can manage your model list and region priorities using custom `models.json` files.

| Command                                             | Description                                           |
| --------------------------------------------------- | ----------------------------------------------------- |
| `Google Agent Platform: Open Workspace models.json` | Creates/opens `.vscode/models.json` for team sharing. |
| `Google Agent Platform: Open User models.json`      | Creates/opens a private user-level `models.json`.     |

See [Model Discovery & Project Switching](Model-Discovery-&-Project-Switching#custom-model-catalog) for more details on precedence and features.

## Retry behavior

`vertexAiChat.retryMaxDurationMinutes` controls how long the extension will retry transient API failures
before failing the request. This helps reduce interruptions from temporary rate limits or service unavailability.

## Commit message prompt

`vertexAiChat.commitMessagePrompt` replaces the default Conventional Commits system prompt used by **Google Agent Platform: Generate Commit Message**. Leave it empty to retain the built-in behavior. Because a custom value is a complete replacement, include all formatting and output constraints your team needs.

See [AI Commit Message Generator](AI-Commit-Message-Generator#customize-the-prompt) for an example and multi-root behavior.

## Recommended settings

- Set `vertexAiChat.projectId` in the workspace when working across multiple Google Cloud projects.
- Keep `enableUserLabel` and `enableProjectLabel` off unless your organization wants cost attribution labels.
- Use `hideBillingWarning=true` only after you understand that the dashboard uses estimated costs, not invoice totals.
