# Diagnostics & Troubleshooting

Use these steps when the extension does not behave as expected.

## Table of Contents

- [Diagnostics \& Troubleshooting](#diagnostics--troubleshooting)
  - [Table of Contents](#table-of-contents)
  - [Check the output channel](#check-the-output-channel)
  - [Refresh models](#refresh-models)
  - [Authentication issues](#authentication-issues)
    - [Standard Credentials (ADC)](#standard-credentials-adc)
    - [Service Accounts](#service-accounts)
  - [Common problems](#common-problems)
  - [Old settings migration](#old-settings-migration)
  - [Debug tools](#debug-tools)

## Check the output channel

Open the VS Code Output panel and select **Vertex AI Models Chat Provider**.

This channel logs:

- model discovery progress
- authentication errors
- tool dump output
- request and usage diagnostics

## Refresh models

If model availability changes, refresh manually:

- `Google Agent Platform: Refresh Models`

If discovery fails, the extension may also show a warning or error message.

## Authentication issues

### Standard Credentials (ADC)

If credentials are invalid or expired, run:

```bash
gcloud auth application-default login --project YOUR_PROJECT_ID --quiet
```

The extension can prompt you for sign-in and attempt recovery when it detects expired credentials.

In a remote window, the action is labelled **Login with local gcloud** when the extension runs in the local/UI host. It then uses the Google Cloud CLI installed on the client, not the SSH host or container, and refreshes models after a successful login. If the extension runs in the workspace host, `gcloud` must be available remotely.

### Service Accounts

If you see a warning: *"Vertex AI: Could not load Service Account 'Name'..."*:

- The selected stored secret may have been removed or become unreadable.
- Use `Google Agent Platform: Select Authentication Method` to re-select a valid key or switch back to ADC.
- To update an imported key after its source file changes, import it again with the same friendly name and confirm **Replace**.
- Use `Google Agent Platform: Remove Stored Service Account` to delete credentials that are no longer needed.
- You can suppress this warning for a specific project by clicking **"Don't Show Again"** in the notification.

## Common problems

| Problem                                        | Likely cause                                                     | Fix                                                                                                              |
| ---------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| No models appear in Chat                       | `vertexAiChat.projectId` missing or invalid                      | Set `vertexAiChat.projectId` in VS Code settings.                                                                |
| Discovery returns no models                    | Vertex AI API not enabled, wrong region, or missing model access | Enable Vertex AI API and make sure the chosen models are available in the Model Garden.                          |
| Claude Fable 5 is missing                      | Mandatory data-sharing opt-in required                           | See [Enabling Claude Fable 5](Enabling-Claude-Fable-5) for the one-time fix.                                     |
| Commit messages unavailable in a remote window | `vscode.git` runs in a different extension host                  | Install both extensions in the same host if this secondary feature is required; chat and tools remain available. |
| Cost dashboard warning persists                | `hideBillingWarning` unset                                       | Set `vertexAiChat.hideBillingWarning` to `true` if you understand the estimate behavior.                         |

## Old settings migration

If you previously used the legacy `vertexAnthropic` namespace, the extension automatically migrates:

- `vertexAnthropic.projectId` → `vertexAiChat.projectId`
- `vertexAnthropic.hideBillingWarning` → `vertexAiChat.hideBillingWarning`

## Debug tools

The extension also exposes a tool dump command for debugging installed language model tools:

- `Google Agent Platform: Dump Installed Tools Schema`

This command writes tool names, descriptions, and input schemas to the output channel.
