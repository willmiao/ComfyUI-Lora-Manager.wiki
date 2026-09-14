## Overview

LoRA Manager can use an LLM (Large Language Model) provider to read a model card (README) from a supported model source and extract structured metadata automatically.

This page explains how to configure a provider and what features make use of it.

---

## Configuration

Open **Settings → AI Provider** and set the following:

| Field | Description |
|---|---|
| **Provider** | Select your LLM provider. |
| **API Base URL** | Populated automatically for preset providers. Set manually for **Custom**. |
| **API Key** | Required for most providers. Not needed for local Ollama. |
| **Model** | The model to use for extraction. Select from the catalog or type a custom name. |

Available providers:

- OpenAI
- Ollama (local)
- DeepSeek
- Groq
- OpenRouter
- Gemini
- OpenCode Go
- Custom (OpenAI-compatible)

All providers use the OpenAI-compatible API format, so any compatible endpoint (vLLM, LM Studio, etc.) works with the **Custom** option.

---

## What Uses the AI Provider

### Enrich Metadata with AI

Right-click a model that is linked to a model source and select **Enrich Metadata with AI**. LoRA Manager fetches the model card (README) from that source and sends it to the configured LLM. The LLM extracts the following fields, which are then written to the model's .metadata.json:

- **base_model** -- overwritten; a linked model source is treated as authoritative
- **Trigger words (civitai.trainedWords)** -- overwritten
- **Short description (civitai.description)** -- overwritten; shown as "About this version"
- **Model description (modelDescription)** -- the model card converted to HTML, shown in the Model Description tab
- **Tags** -- merged with existing tags, deduplicated
- **Preview image** -- downloaded and optimized when found in the model card
- **Notes** -- plain-text usage summary from the model card
- **Usage tips** -- structured JSON with recommended strength ranges, CLIP skip, etc.

Enrichment only runs on models that are linked to a source whose model card the backend can read:

| Model source | Link | Enrich Metadata with AI |
|---|---|---|
| Hugging Face | yes | yes |
| ModelScope | yes | yes |
| TensorArt | yes | no (link only) |

Because a linked source is treated as authoritative, running enrichment again overwrites the fields listed above. Fields the LLM does not find in the model card are left untouched, and an existing local preview image is never replaced.

Link a model first with **Link to Model Source** in the right-click context menu. Linking records the source in the model's metadata as `source_platform` + `source_url`; Hugging Face links also keep `hf_url` for backwards compatibility. TensorArt pages cannot be read by the backend, so linking one stores the page URL (and keeps the "View on TensorArt" link working) while the **Enrich Metadata with AI** entry stays disabled with an explanation on hover. Hugging Face and ModelScope repositories can also be downloaded directly from the download dialog (**Download Model from URL**).

---

## Recommended Models

- **Online:** deepseek-v4-flash -- extremely fast and cheap.
- **Local:** qwen3.5:9b Q4_K_M -- good balance of quality and resource usage.

---

More LLM-powered features are planned and will be added gradually.
