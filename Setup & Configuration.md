# Setup & Configuration

Configure the extension with your Google Cloud project and usage preferences.

## Table of Contents
- [Key settings](#key-settings)
- [Example workspace settings](#example-workspace-settings)
- [Workspace vs global settings](#workspace-vs-global-settings)
- [Automatic configuration migration](#automatic-configuration-migration)
- [Retry behavior](#retry-behavior)
- [Recommended settings](#recommended-settings)

## Key settings

All settings use the `vertexAiChat` namespace.

| Setting                                | Type      | Default | Description                                                                         |
| -------------------------------------- | --------- | ------- | ----------------------------------------------------------------------------------- |
| `vertexAiChat.projectId`               | `string`  | `""`    | Required. The GCP Project ID used for Vertex AI authentication and model discovery. |
| `vertexAiChat.retryMaxDurationMinutes` | `integer` | `30`    | Maximum retry duration for transient API failures such as `429` or `503`.           |
| `vertexAiChat.hideBillingWarning`      | `boolean` | `false` | Hide the estimated cost warning banner in the usage dashboard.                      |
| `vertexAiChat.enableUserLabel`         | `boolean` | `false` | Opt in to add your user email as a `vscode-vertex-ai-user` label.                   |
| `vertexAiChat.enableProjectLabel`      | `boolean` | `false` | Opt in to add the workspace name as a `vscode-vertex-ai-project` label.             |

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

The extension automatically re-runs model discovery when `vertexAiChat.projectId` changes.

## Automatic configuration migration

If you previously used the older `vertexAnthropic` configuration namespace, the extension automatically migrates
`vertexAnthropic.projectId` and `vertexAnthropic.hideBillingWarning` into `vertexAiChat`.

## Retry behavior

`vertexAiChat.retryMaxDurationMinutes` controls how long the extension will retry transient API failures
before failing the request. This helps reduce interruptions from temporary rate limits or service unavailability.

## Recommended settings

- Set `vertexAiChat.projectId` in the workspace when working across multiple Google Cloud projects.
- Keep `enableUserLabel` and `enableProjectLabel` off unless your organization wants cost attribution labels.
- Use `hideBillingWarning=true` only after you understand that the dashboard uses estimated costs, not invoice totals.
