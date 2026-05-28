# Cost Attribution Labels

The extension supports optional cost attribution labels for Vertex AI API requests.

## Table of Contents
- [Why labels matter](#why-labels-matter)
- [Opt-in settings](#opt-in-settings)
- [How values are created](#how-values-created)
    - [User label](#user-label)
    - [Project label](#project-label)
- [Label sanitation rules](#label-sanitation-rules)
- [What this means for users](#what-this-means-for-users)

## Why labels matter

When enabled, the extension adds labels to Vertex AI requests so your organization can track usage and cost in Google Cloud more precisely.

This is especially useful for:

- understanding which workspace generated the request
- connecting costs to individual developers
- attributing spend inside shared projects

## Opt-in settings

| Setting                           | Default | Effect                                                                    |
| --------------------------------- | ------- | ------------------------------------------------------------------------- |
| `vertexAiChat.enableUserLabel`    | `false` | Adds `vscode-vertex-ai-user` to requests using your Google account email. |
| `vertexAiChat.enableProjectLabel` | `false` | Adds `vscode-vertex-ai-project` using the active workspace name.          |

Both settings are disabled by default to respect privacy.

## How values are created

### User label

If `vertexAiChat.enableUserLabel` is enabled, the extension attempts to read the current Google Cloud account email using:

```bash
gcloud config get-value account
```

It then sanitizes the value and sends it as:

```text
vscode-vertex-ai-user=your_email@example.com
```

### Project label

If `vertexAiChat.enableProjectLabel` is enabled, the extension uses the current VS Code workspace folder name or workspace name.

It sends the label as:

```text
vscode-vertex-ai-project=your_workspace_name
```

## Label sanitation rules

Labels are transformed to meet GCP requirements:

- converted to lowercase
- only letters, numbers, hyphens, and underscores are allowed
- must start with a lowercase letter
- maximum length is 63 characters

If a value does not start with a letter, the extension prefixes it with `v_`.

## What this means for users

- Enable one or both settings only if your organization wants richer billing attribution.
- The extension stores label state in memory and attaches labels to every request sent to the Vertex AI provider.
- Labels are only sent when the corresponding setting is enabled.
