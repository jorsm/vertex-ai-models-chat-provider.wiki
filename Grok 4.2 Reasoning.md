# Grok 4.2 Reasoning

Grok 4.2 Reasoning was removed from the bundled model catalog in extension version 0.6.4.

The extension now supports Grok through the dedicated [Grok 4.6](Grok-4.6) provider, with Low, Medium, and High reasoning effort, vision, and tool calling. Existing custom catalogs should migrate from `grok-4.2-reasoning` and the `maas` vendor to one of the supported Grok 4.6 IDs using the `grok` vendor.
