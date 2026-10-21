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
      - [1. Configure the corporate network proxy in `gcloud` (on VPN / corporate network)](#1-configure-the-corporate-network-proxy-in-gcloud-on-vpn--corporate-network)
      - [2. Remove the proxy from `gcloud` (off VPN / direct internet connection)](#2-remove-the-proxy-from-gcloud-off-vpn--direct-internet-connection)
      - [3. Recommended alternative: switch between direct and VPN networks with a single command (`gcloud` configurations)](#3-recommended-alternative-switch-between-direct-and-vpn-networks-with-a-single-command-gcloud-configurations)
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

- **Direct extension HTTP requests work automatically:** VS Code's networking stack automatically detects and honors your operating system's proxy settings and `.pac` scripts. As a result, HTTP calls made directly by the extension (model discovery, chat streaming, and commit generation) pass through the corporate network proxy out of the box.
- **`gcloud` CLI commands do not:** The `gcloud` CLI (which is Python-based) does **not** interpret `.pac` files or inherit VS Code's proxy routing automatically. When direct outbound internet traffic is blocked by a firewall, `gcloud` commands—such as `gcloud auth print-identity-token` (which the extension runs in the background to acquire and refresh tokens), `gcloud auth login`, or `gcloud auth application-default login`—hang while attempting a direct connection to `oauth2.googleapis.com:443` and eventually fail with a timeout (`gcloud timed out`).

> **Tip**: If your organization configures its proxy via an automatic `.pac` URL (e.g., `http://proxy-config.corp.internal/proxy.pac`) and you do not know the underlying proxy server address, open that `.pac` URL in a browser or text editor and look for the `PROXY <host>:<port>` value returned by `FindProxyForURL`.

Below are the steps to **configure** the network proxy in `gcloud` when connected to a corporate network/VPN, **remove** it when back on a direct connection, or **switch between both with a single command** using `gcloud` named configurations.

#### 1. Configure the corporate network proxy in `gcloud` (on VPN / corporate network)

Open a terminal and set the proxy type, address, and port:

```bash
gcloud config set proxy/type http
gcloud config set proxy/address <PROXY_HOST>
gcloud config set proxy/port <PROXY_PORT>
```

If your corporate proxy requires domain credentials (returning `407 Proxy Authentication Required`), also configure your username and password:

```bash
gcloud config set proxy/username <PROXY_USERNAME>
gcloud config set proxy/password <PROXY_PASSWORD>
```

Verify immediately that `gcloud` can acquire an identity token through the proxy:

```bash
gcloud auth print-identity-token
```

Once the command prints a token, run `Google Agent Platform: Refresh Models` from the VS Code Command Palette.

#### 2. Remove the proxy from `gcloud` (off VPN / direct internet connection)

When you disconnect from the corporate VPN or move to a direct network where the internal proxy host is unreachable, clear the proxy settings in `gcloud`:

```bash
gcloud config unset proxy/type
gcloud config unset proxy/address
gcloud config unset proxy/port
gcloud config unset proxy/username
gcloud config unset proxy/password
```

#### 3. Recommended alternative: switch between direct and VPN networks with a single command (`gcloud` configurations)

To avoid running multiple `set` and `unset` commands every time you toggle your VPN, create two named configurations in `gcloud` once (for example, keep `default` for direct internet access and create `vpn` for the corporate network):

```bash
# Create and configure a dedicated profile for the corporate network / VPN
gcloud config configurations create vpn
gcloud config set account <YOUR_GOOGLE_ACCOUNT_EMAIL>
gcloud config set project <YOUR_GCP_PROJECT_ID>
gcloud config set proxy/type http
gcloud config set proxy/address <PROXY_HOST>
gcloud config set proxy/port <PROXY_PORT>
# Optional: only if your proxy requires authentication (HTTP 407)
gcloud config set proxy/username <PROXY_USERNAME>
gcloud config set proxy/password <PROXY_PASSWORD>
```

From then on, switch between network environments with a single command:

- **When connecting to the corporate network or VPN:**

  ```bash
  gcloud config configurations activate vpn
  ```

- **When disconnecting from the VPN (direct internet):**

  ```bash
  gcloud config configurations activate default
  ```

## Common problems

| Problem                                        | Likely cause                                                     | Fix                                                                                                                                                           |
| ---------------------------------------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| No models appear in Chat                       | `vertexAiChat.projectId` missing or invalid                      | Set `vertexAiChat.projectId` in VS Code settings.                                                                                                             |
| Discovery returns no models                    | Vertex AI API not enabled, wrong region, or missing model access | Enable Vertex AI API and make sure the chosen models are available in the Model Garden.                                                                       |
| `gcloud` command times out (`gcloud timed out`) | Corporate network proxy / VPN blocks direct CLI connections     | Configure proxy settings in `gcloud` (see [Using `gcloud` behind a corporate network proxy or VPN](#using-gcloud-behind-a-corporate-network-proxy-or-vpn)). |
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
