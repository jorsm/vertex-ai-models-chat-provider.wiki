# Vertex AI Models Chat Provider Wiki

Welcome to the documentation for the **Vertex AI Models Chat Provider** extension. This wiki explains how to use Google Gemini, Anthropic Claude, and xAI Grok through Vertex AI inside VS Code, with a focus on model discovery, cost tracking, and workspace billing controls.

## Key Features

- **⚡ Native Integration**: Uses standard VS Code Chat without separate UI windows.
- **🔒 Secure Auth**: Support for ADC (`gcloud auth`) and Service Account JSON keys.
- **🌐 Remote Development**: Install the extension in the remote workspace and authenticate in that environment for Remote SSH, Dev Containers, and Codespaces.
- **🏢 Billing Scoping**: Configure Project IDs per workspace to keep costs separate.
- **🗂️ Custom Model Catalog**: Override the default model list with workspace (`.vscode/models.json`) or user-level catalogs.
- **🤖 Coding Models**: Use the focused Gemini, Claude, and Grok 4.6 catalog directly from the VS Code model picker.
- **📊 Usage Tracking**: Real-time cost estimation and ECharts-powered dashboard.
- **🏷️ Cost Attribution Labels**: Opt-in request labels for Gemini and Anthropic Claude PayGo usage in Cloud Billing and BigQuery.
- **🪄 AI Commit Messages**: Generate professional commit messages using Vertex AI.
