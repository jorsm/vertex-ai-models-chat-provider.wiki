# Cost Attribution Labels

The extension supports optional cost attribution labels for Vertex AI API requests.

> **Support:** Labels are sent with **Gemini** and **Anthropic Claude** requests. They are not currently attached to Grok requests through Vertex AI's OpenAI-compatible endpoint. For Gemini and Claude, Google Cloud forwards request labels to Billing only for **PayGo** usage; Provisioned Throughput does not receive them.

## Table of Contents

- [Cost Attribution Labels](#cost-attribution-labels)
  - [Table of Contents](#table-of-contents)
  - [Why labels matter](#why-labels-matter)
  - [Opt-in settings](#opt-in-settings)
  - [How values are created](#how-values-are-created)
    - [User label](#user-label)
    - [Project label](#project-label)
  - [Label sanitation rules](#label-sanitation-rules)
  - [Billing visibility and best practices](#billing-visibility-and-best-practices)
  - [What this means for users](#what-this-means-for-users)

## Why labels matter

When enabled, the extension adds labels to Vertex AI requests so your organization can track usage and cost in Google Cloud more precisely.

This is especially useful for:

- understanding which workspace generated the request
- connecting costs to individual developers
- attributing spend inside shared projects

## Opt-in settings

| Setting                           | Default | Effect                                             |
| --------------------------------- | ------- | -------------------------------------------------- |
| `vertexAiChat.enableUserLabel`    | `false` | Adds `vscode-vertex-ai-user` label to requests.    |
| `vertexAiChat.userLabelValue`     | `""`    | Custom value for the user label (optional).        |
| `vertexAiChat.enableProjectLabel` | `false` | Adds `vscode-vertex-ai-project` label to requests. |
| `vertexAiChat.projectLabelValue`  | `""`    | Custom value for the project label (optional).     |

Both `enable` settings are disabled by default to respect privacy.

## How values are created

### User label

If `vertexAiChat.enableUserLabel` is enabled, the value is determined as:

1. **Custom Value**: If `vertexAiChat.userLabelValue` is set, it is used directly.
2. **Automatic Detection**: If no custom value is set, the extension uses the active Service Account `client_email` or the first output line of `gcloud config get-value account` when it is a valid email address. Component-update notices or other CLI output are never used as a label value.

It then sanitizes the value and sends it as:

```text
vscode-vertex-ai-user=sanitized-value
```

### Project label

If `vertexAiChat.enableProjectLabel` is enabled, the value is determined as:

1. **Custom Value**: If `vertexAiChat.projectLabelValue` is set, it is used.
2. **Workspace Detection**: If no custom value is set, the extension uses the current VS Code workspace name or the name of the active workspace folder.

It sends the label as:

```text
vscode-vertex-ai-project=sanitized-value
```

## Label sanitation rules

Labels are transformed to meet GCP requirements:

- converted to lowercase
- only letters, numbers, hyphens, and underscores are allowed
- must start with a lowercase letter
- maximum length is 63 characters

If a value does not start with a letter, the extension prefixes it with `v_`.

## Billing visibility and best practices

Google documents the [request-label mechanism and its Billing limitations](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/capabilities/add-labels-to-api-calls). The extension uses that documented mechanism for Gemini and Claude. A label is expected in Cloud Billing and BigQuery only for PayGo requests, and billing data can take time to appear after a request.

Prefer an explicit, stable, low-cardinality custom value such as `team-platform` or `employee-123`. Do not put personal, sensitive, or rapidly changing values in labels: label values are visible in billing exports, and Google can stop forwarding a key after too many distinct values.

If an enabled label has neither a usable custom value nor an automatic fallback, the extension sends the request without that label and shows one VS Code warning and one output-channel warning. Set the custom value or disable the setting before relying on the dimension in reports.

## What this means for users

- Enable one or both settings only if your organization wants richer billing attribution.
- Gemini and Claude labels are attached only when the corresponding setting is enabled and has a valid value.
- Grok currently logs resolved labels but does not attach them to Google Cloud Billing metadata.
