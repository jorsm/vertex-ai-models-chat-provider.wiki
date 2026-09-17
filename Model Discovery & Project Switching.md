# Model Discovery & Project Switching

This extension discovers available Vertex AI models automatically based on your configured Google Cloud project.

## Table of Contents
- [How discovery works](#how-discovery-works)
- [Custom Model Catalog](#custom-model-catalog)
- [Supported models](#supported-models)
- [Switching projects](#switching-projects)
- [Manual refresh](#manual-refresh)
- [Authentication and errors](#authentication-and-errors)

## How discovery works

When the extension starts, it probes supported GCP regions in order:

1. `global`
2. `us-east5`
3. `europe-west1`
4. `asia-southeast1`

For each region, it checks whether the models configured in the effective catalog are available in your project. The catalog is resolved from `models.json` with the following precedence:

1. **Workspace**: `.vscode/models.json` (inside your workspace root)
2. **User**: A private `models.json` in the extension's global storage
3. **Bundled**: The default catalog shipped with the extension

The extension then registers only the models that respond successfully.

## Custom Model Catalog

You can customize the list of models and region priorities by creating your own `models.json` file. This is useful for organization-specific policies or pinning specific model versions.

### Creating/Editing the Catalog

Use the following commands from the Command Palette (`Ctrl+Shift+P`):

- `Google Agent Platform: Open Workspace Models Catalog File`: Creates (if missing) and opens `.vscode/models.json`. This file can be committed to Git to share model configurations with your team.
- `Google Agent Platform: Open User Models Catalog File`: Creates (if missing) and opens your private user-level `models.json`.

### Features

- **Seeding**: On first run, the command will seed your custom file with a copy of the internal catalog.
- **IntelliSense**: Both files support full JSON schema validation and autocomplete for fields like `vendor` (`google`, `anthropic`, `grok`), required properties, and pricing structures.
- **Auto-Refresh**: Saving a custom `models.json` automatically triggers a re-discovery process and refreshes the Copilot Chat model picker within ~300ms.

> **Note**: A custom file fully **replaces** the bundled catalog (it is not merged). If your custom file has a parse error, the extension will log an error and fall back to the next tier in the precedence list.


## Supported models

The bundled catalog focuses on Google Gemini, Anthropic Claude, and xAI Grok models suited to coding and agent workflows.

### Google Gemini

- `Gemini 3.8 Flash`
- `Gemini 3.8 Flash (High)`
- `Gemini 3.7 Flash`
- `Gemini 3.7 Flash (High)`
- `Gemini 3 Flash`
- `Gemini 3 Flash (High)`
- `Gemini 3.1 Pro`

### Anthropic Claude

- `Claude Fable 5.1`
- `Claude Fable 5.1 (Max)`
- `Claude Fable 5`
- `Claude Fable 5 (Max)`
- `Claude Opus 5`
- `Claude Opus 5 (Max)`
- `Claude Opus 4.8`
- `Claude Sonnet 5`
- `Claude Sonnet 5 (Max)`
- `Claude Sonnet 4.6`
- `Claude Haiku 4.5`

### xAI Grok

- `Grok 4.6` (High effort by default)
- `Grok 4.6 (Low)`
- `Grok 4.6 (Medium)`

See [Grok 4.6](Grok-4.6) for availability, reasoning effort, vision, pricing, and custom-catalog details.

## Switching projects

The extension uses `vertexAiChat.projectId` to determine which GCP project to query.

- If `vertexAiChat.projectId` is set in the workspace or user settings, the extension will automatically use that project for discovery and inference.
- When the project ID changes, the extension automatically re-runs discovery and updates the available model list.

To switch projects, update your workspace settings and save. You should see a notification that discovery has restarted.

You can verify the active Project ID and its configuration source (e.g. Workspace vs Global setting) by hovering over the [Status Bar](Usage-&-Billing#status-bar-indicators).

## Manual refresh

If your project permissions or model availability changes, refresh discovery manually:

- `Google Agent Platform: Refresh Models`

This is useful after enabling new models in the Vertex AI Model Garden or changing IAM roles.

## Authentication and errors

If authentication fails, the extension may prompt you to sign in with Google Cloud.

It can help you recover by running:

```bash
gcloud auth application-default login --project YOUR_PROJECT_ID --quiet
```

If no models are found, verify:

- `vertexAiChat.projectId` is set correctly
- The Vertex AI API is enabled
- Your account has `roles/aiplatform.user`
- The models you want are enabled in the Vertex AI Model Garden
