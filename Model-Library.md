# Model Library

LoRA Manager provides a visual library for models, their metadata, previews, trigger words, and local files.

## Supported model types

The main library pages cover:

- **LoRAs**
- **Checkpoints and diffusion models**
- **Embeddings**

Optional **Other Models** support adds VAE, Upscaler, Text Encoder, CLIP Vision, and ControlNet files. Enable it under **Settings → Library**, then choose the subtypes you want to manage. VAE, Upscaler, and Text Encoder are enabled initially; CLIP Vision and ControlNet can be enabled separately.

## Multiple model roots

A model type can use more than one root folder. This is different from the removed multi-library feature: there is one active LoRA Manager library, with multiple roots inside it.

In ComfyUI plugin mode, primary roots come from ComfyUI. **Settings → Library → Extra Folder Paths** adds roots visible only to LoRA Manager. In standalone mode, configure primary roots under **Settings → Model Paths**.

Use the model type's settings to choose its default download root. More specific download routing is covered in [Downloading and Organizing Models](./Downloading-and-Organizing-Models).

## Browse and search

The library provides:

- A folder tree with folder creation, renaming, deletion, and drag-and-drop organization.
- Search by fields such as file name, model name, creator, tags, and LoRA trigger words.
- Filters for base model, tags, model type, license, and other available attributes.
- Saved filter presets and bulk selection.
- Image or video previews, model details, version information, and usage notes.
- Optional example-image cycling when hovering over a model card. Configure this under **Settings → Interface → Card Preview**.

Trigger-word search is optional in the LoRAs page's search options. Model name, file name, and trigger-word search are separate choices, so enable the fields you actually need.

The **License** filter can narrow results by individual CivitAI permissions: no credit required, selling generated content, selling the model itself or merged versions, offering generation services, creating merges, and allowing merges to use different permissions. Available results depend on the license metadata supplied for each model.

## Metadata and previews

Open a model to view or edit its metadata, notes, usage tips, trigger words, tags, and preview. Metadata can be fetched from supported sources or edited locally.

LoRA Manager stores its own metadata in `.metadata.json` sidecars. By default, sidecars and preview images are stored next to the model file. **Settings → Library → Sidecar Storage** can instead place them in a centralized directory that mirrors the library structure.

Changing the storage mode does not move existing sidecars automatically. Use **Migrate Sidecars Now** to move existing files between the two layouts.

`.civitai.info` files belong to third-party tools, not LoRA Manager. LoRA Manager only reads them in supported migration or metadata-recovery cases and does not manage them as its own sidecars.

## Sampling presets

Checkpoint and diffusion-model details include a **Sampling Preset** section for steps, CFG, sampler, and scheduler. **Recommended** values are inferred from available example-image generation metadata. **Custom** stores per-model overrides, and individual fields can be restored to their inferred values.

Use **Send Preset to Workflow** to apply the current values to compatible ComfyUI sampler nodes. The `Model Sampling Preset (LoraManager)` node can instead resolve Recommended or Custom values from the actual model at execution; Manual mode uses its current widget values. See [ComfyUI Integration](./ComfyUI-Integration).

## Refresh, offline drives, and cache rebuilding

Use **Refresh** for normal disk reconciliation after external file changes. The Refresh menu can limit work to one root; a folder's context menu can limit it to one folder.

If a model root is temporarily offline, its entries remain visible with an offline indication. Metadata refresh skips unavailable drives. Reconnect the drive and refresh the affected root or folder to make it available again.

Use **Rebuild Cache** from the Refresh menu only for cache-related problems. Rebuild the affected category rather than rebuilding every library by default.

## Other Models and OpenModelDB

The Other Models page supports browsing, searching, filtering, moving, deleting, previews, and downloads into subtype-specific roots.

For Upscalers, LoRA Manager can use OpenModelDB metadata when CivitAI has no matching record. OpenModelDB pages can also be pasted into the download dialog. This fallback applies to Upscalers, not every Other Models subtype.

## Related guides

- [Getting Started](./Getting-Started)
- [Downloading and Organizing Models](./Downloading-and-Organizing-Models)
- [Example Images](./Example-Images)
- [AI Provider Setup](./AI-Provider-Setup)
- [Configuration](./Configuration)
