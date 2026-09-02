# Enabling Claude Fable 5 and 5.1

If **Claude Fable 5** or **Claude Fable 5.1** does not appear in the extension's model picker (or fails with a `403 PERMISSION_DENIED` error during discovery), enable the model in Google Cloud Model Garden and complete its required access terms.

## The Problem

Both Fable models are covered by Google's **Advanced AI Safety Addendum**. The Fable 5.1 documentation states that prompts and responses can be stored for up to 30 days solely to monitor potential abuse. If the required Model Garden access terms are not accepted for the project, the API rejects the model and [Smart Discovery](Model-Discovery-&-Project-Switching) cannot register it.

### Symptoms

- Claude Fable 5 or 5.1 is enabled in Model Garden but is missing from the VS Code Chat model picker.
- The extension's output channel shows an error when probing for `claude-fable-5` or `claude-fable-5-1`.
- Other models in the same project work perfectly.

## Enable the model

1. Open **Model Garden** in the Google Cloud console for the project configured in `vertexAiChat.projectId`.
2. Find and enable the required Fable model.
3. Read and accept the Advanced AI Safety Addendum and any model access terms.
4. Run **Google Agent Platform: Refresh Models** in VS Code.

See the official [Claude Fable 5 documentation](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/claude/fable-5) and [Claude Fable 5.1 documentation](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/claude/fable-5-1) for the current enablement, region, and data-governance requirements.

## Verification

After running the fix:

1. Run the command **Google Agent Platform: Refresh Models** in VS Code.
2. Check the **Vertex AI Models Chat Provider** output channel.
3. The enabled Fable model should now appear in your model picker.

## Requirements & Caveats

- **Data governance:** Review the Advanced AI Safety Addendum with your security and compliance teams before enabling either model.
- **Project scope:** Model Garden enablement applies to the configured Google Cloud project. Repeat the process when switching to a project that has not accepted the terms.
- **Region availability:** Let the extension's model discovery select a supported region, or consult the current Google model documentation before pinning a custom catalog or region.
