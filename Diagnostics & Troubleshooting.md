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
    - [Using `gcloud` behind a corporate network proxy or VPN](#using-gcloud-behind-a-corporate-network-proxy-or-vpn)
      - [Switching between direct and VPN networks with a single command (`gcloud` configurations)](#switching-between-direct-and-vpn-networks-with-a-single-command-gcloud-configurations)
  - [Multi-window VS Code behavior with Copilot SDK](#multi-window-vs-code-behavior-with-copilot-sdk)
    - [Workarounds](#workarounds)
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

### Using `gcloud` behind a corporate network proxy or VPN

Does your machine connect to the internet through a corporate HTTP proxy or VPN (for example, configured via operating system proxy settings or an automatic `.pac` Proxy Auto-Configuration script)?

- **Direct extension HTTP requests work automatically:** VS Code's Chromium-based networking stack automatically detects and honors your operating system's proxy settings and executes `.pac` scripts. As a result, HTTP calls made directly by the extension (model discovery, chat streaming, and commit generation) pass through the corporate network proxy out of the box.
- **`gcloud` CLI commands do not work with `.pac` scripts or OS-only proxy settings:** As documented by Google, the `gcloud` CLI honors standard `http_proxy`, `https_proxy`, and `no_proxy` environment variables. However, operating system proxy dialogs (such as Windows *Internet Settings*) do not automatically export those environment variables to terminal processes, and when a corporate network or VPN uses an automatic **`.pac` script** (`AutoConfigURL`), the Python-based `gcloud` CLI cannot download and execute the JavaScript `.pac` file to resolve the proxy server. When direct outbound traffic is blocked by a firewall, `gcloud` commands—such as `gcloud auth print-identity-token` (which the extension runs in the background), `gcloud auth login`, or `gcloud auth application-default login`—hang while attempting a direct connection to `oauth2.googleapis.com:443` and eventually fail with a timeout (`gcloud timed out`).

To configure `gcloud` to work behind a network proxy, follow the official Google Cloud documentation:

- [Configuring the gcloud CLI for use behind a proxy/firewall](https://docs.cloud.google.com/sdk/docs/proxy-settings)

> **Tip**: If your organization configures its proxy via an automatic `.pac` URL (e.g., `http://proxy-config.corp.internal/proxy.pac`) and you do not know the underlying proxy server address, open that `.pac` URL in a browser or text editor and look for the `PROXY <host>:<port>` value returned by `FindProxyForURL`.

#### Switching between direct and VPN networks with a single command (`gcloud` configurations)

Instead of manually setting and unsetting the proxy properties every time you toggle your VPN, you can create two named configurations in `gcloud` once (for example, keep `default` for direct internet access and create `vpn` for the corporate network with the proxy properties configured per the [official guide](https://docs.cloud.google.com/sdk/docs/proxy-settings)):

- **When connecting to the corporate network or VPN:**

  ```bash
  gcloud config configurations activate vpn
  ```

- **When disconnecting from the VPN (direct internet):**

  ```bash
  gcloud config configurations activate default
  ```

After switching configurations, run `Google Agent Platform: Refresh Models` from the VS Code Command Palette.

## Multi-window VS Code behavior with Copilot SDK

> **Warning:** This applies when using VS Code Chat in **Copilot SDK** mode instead of **Local** mode.

VS Code's **Local** chat runs directly in the active window's Extension Host, so it always uses that window's workspace settings (`vertexAiChat.projectId`, `enableProjectLabel`, `projectLabelValue`, `thinkingEffortByModel`) and logs to that window's Output channel.

By contrast, **Copilot SDK** runs in a single shared `agenthost` process across all open VS Code windows, and its BYOK bridge binds to **one** window's Extension Host (typically the first window opened). When multiple VS Code windows are open:

- **Workspace overrides from another window may apply:** A Copilot SDK chat started in Window B can be routed through Window A. If Window A has no folder open, uses a different `projectId`/`projectLabelValue`, or overrides `vertexAiChat.enableProjectLabel` to `false`, requests may be attributed to the wrong project or fail (for example, `HTTP 400: Missing required label 'vscode-vertex-ai-project'`, retried by Copilot SDK as `502`).
- **Logs appear in the bridge window:** Your active window's **Google Agent Platform for Copilot Chat** Output channel may show no request logs while the failure is logged in the other open window (which also shows a blocking notification with **Show Output**).

### Workarounds

1. Prefer **Local** chat mode when working across multiple open VS Code windows with different settings or projects.
2. Alternatively, keep a single VS Code window open (or open your primary workspace first), and avoid leaving an empty window or a workspace with `enableProjectLabel: false` open alongside proxy-enforced workspaces.

## Common problems

| Problem                                        | Likely cause                                                     | Fix                                                                                                                                                           |
| ---------------------------------------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| No models appear in Chat                       | `vertexAiChat.projectId` missing or invalid                      | Set `vertexAiChat.projectId` in VS Code settings.                                                                                                             |
| Discovery returns no models                    | Vertex AI API not enabled, wrong region, or missing model access | Enable Vertex AI API and make sure the chosen models are available in the Model Garden.                                                                       |
| `gcloud` command times out (`gcloud timed out`) | Corporate network proxy / VPN blocks direct CLI connections     | Configure proxy settings in `gcloud` (see [Using `gcloud` behind a corporate network proxy or VPN](#using-gcloud-behind-a-corporate-network-proxy-or-vpn)). |
| Copilot SDK returns `502` / missing-label `400` or active Output channel is empty | Another VS Code window is hosting the shared Copilot SDK `agenthost` BYOK bridge | Switch to **Local** chat mode or close conflicting VS Code windows (see [Multi-window VS Code behavior with Copilot SDK](#multi-window-vs-code-behavior-with-copilot-sdk)). |
| Claude Fable 5 is missing                      | Mandatory data-sharing opt-in required                           | See [Enabling Claude Fable 5](Enabling-Claude-Fable-5) for the one-time fix.                                                                                  |
| Commit messages unavailable in a remote window | `vscode.git` runs in a different extension host                  | Install both extensions in the same host if this secondary feature is required; chat and tools remain available.                                              |
| Cost dashboard warning persists                | `hideBillingWarning` unset                                       | Set `vertexAiChat.hideBillingWarning` to `true` if you understand the estimate behavior.                                                                      |

## Old settings migration

If you previously used the legacy `vertexAnthropic` namespace, the extension automatically migrates:

- `vertexAnthropic.projectId` → `vertexAiChat.projectId`
- `vertexAnthropic.hideBillingWarning` → `vertexAiChat.hideBillingWarning`

## Debug tools

The extension also exposes a tool dump command for debugging installed language model tools:

- `Google Agent Platform: Dump Installed Tools Schema`

This command writes tool names, descriptions, and input schemas to the output channel.
