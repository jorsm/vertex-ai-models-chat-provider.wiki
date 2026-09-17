# Grok 4.6

Version 0.6.4 adds xAI Grok 4.6 through Google Cloud Vertex AI's OpenAI-compatible endpoint. The provider is dedicated to Grok 4.6 and is available only through the global Vertex endpoint.

See Google's [Grok 4.6 model page](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/grok/grok-4-6) for the current launch stage, quota, region, and access requirements.

## Enable access

1. Enable the Vertex AI API for your Google Cloud project.
2. Open the Grok 4.6 API Service model card in Model Garden and enable the model.
3. Set `vertexAiChat.projectId` to that project.
4. Run **Google Agent Platform: Refresh Models**.

Grok appears only when the configured project can call `xai/grok-4.6`. Regional endpoints are skipped because Google currently serves this model through the global endpoint.

## Reasoning effort

The extension exposes three picker entries:

| Model picker entry | Model ID | Request behavior |
| --- | --- | --- |
| Grok 4.6 | `grok-4.6` | Uses the service default, currently High |
| Grok 4.6 (Low) | `grok-4.6-low` | Sends `reasoning_effort: low` |
| Grok 4.6 (Medium) | `grok-4.6-medium` | Sends `reasoning_effort: medium` |

Vertex accepts Low, Medium, and High for Grok 4.6. The base entry already represents High, so there is no duplicate High entry. `max` and `xhigh` are not exposed because Vertex rejects them for this model.

## Capabilities and limits

- **Context capacity:** 524,288 tokens
- **Tool calling:** supported, including parallel tool calls and tool-result continuation
- **Vision:** supported for JPEG and PNG image inputs
- **Output:** text
- **Launch stage:** Preview

SVG is a vector document rather than a supported Grok image input. Convert SVG attachments to PNG or JPEG before sending them. The extension forwards supported image bytes to Vertex and does not rasterize SVG files.

## Pricing

The bundled catalog uses Google's two Grok 4.6 rate cards:

| Complete input context | Input | Output | Cache hit |
| --- | ---: | ---: | ---: |
| Up to 200K tokens | $2 / 1M | $6 / 1M | $0.50 / 1M |
| Over 200K tokens | $4 / 1M | $12 / 1M | $1 / 1M |

Once the complete input context exceeds 200K tokens, the long-context rate applies to every token in the request. Complete input includes uncached input, cache hits, and cache writes. The local dashboard is an estimate; Google Cloud Billing remains the invoice source of truth.

## Custom catalogs

Use `"vendor": "grok"` for Grok entries in a custom `models.json`. The Grok provider intentionally accepts only Grok 4.6 and its supported effort suffixes; it is not a generic router for other partner models served through OpenAI-compatible APIs.

Custom catalogs fully replace the bundled catalog. Start from the generated workspace or user catalog so required capability, token-limit, and pricing fields remain present.

## Billing labels

The Grok provider currently logs resolved attribution labels but does not attach them to requests sent through Vertex AI's OpenAI-compatible endpoint. Gemini and Claude remain the providers that send the extension's billing labels.

## Troubleshooting

If Grok does not appear in the picker:

1. Confirm the model is enabled in Model Garden for the configured project.
2. Confirm the project has Vertex AI quota for Grok 4.6.
3. Use the global endpoint and run **Google Agent Platform: Refresh Models**.
4. Check the extension output channel for the discovery response.

For general authentication and discovery problems, see [Diagnostics & Troubleshooting](Diagnostics-&-Troubleshooting).
