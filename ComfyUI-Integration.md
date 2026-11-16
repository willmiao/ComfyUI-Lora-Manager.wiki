# ComfyUI Integration

LoRA Manager includes custom ComfyUI nodes and browser-side integration for applying library assets to workflows.

## LoRA nodes

The main text-driven LoRA nodes include:

- `Lora Loader (LoraManager)`
- `LoRA Text Loader (LoraManager)`
- `Lora Stacker (LoraManager)`
- `Text (LoraManager)` and `Prompt (LoraManager)`
- Pool, Randomizer, Cycler, and WanVideo selection nodes for more specialized workflows

These nodes read A1111-style tags such as `<lora:name:1.0>` from their own LoRA text inputs. The tags are not prompt syntax for a standard `CLIP Text Encode` node.

Use **Copy LoRA Syntax** or autocomplete to insert entries. See [LoRA Syntax and Duplicate Filenames](./LoRA-Syntax-and-Duplicate-Filenames) for file-name and full-path formats.

## Send to ComfyUI

Model and recipe cards can send available entries to a compatible node:

- **Click** appends entries and enables entries already present without duplicating them.
- **Shift+click** replaces the target node's LoRA list where supported.
- A target selector lets you choose the destination node.

You can control available targets in three places:

1. LoRA Manager Settings can exclude node classes or title keywords globally.
2. A ComfyUI node's context menu can exclude that individual node with the workflow.
3. The target selector can exclude a node type and add it to the global exclusion list.

Direct canvas integration is unavailable in standalone-only mode; copied syntax and **Copy Workflow** remain available where supported.

## Trigger words and node labels

LoRA nodes can show and toggle trigger words associated with the selected models. Autocomplete marks LoRAs already present on a node as **Added** or **Off**; selecting an Off entry enables it in place.

ComfyUI's **Node LoRA Label** setting controls whether LoRA rows use file names or library model names. When model names are shown, autocomplete can match those titles as well as filenames.

Node-specific settings are in ComfyUI's own Settings dialog. LoRA Manager's **Settings → ComfyUI Nodes → Open ComfyUI Settings** provides a direct entry in plugin mode.

## Checkpoint and diffusion-model loaders

`Checkpoint Loader (LoraManager)` and `Unet Loader (LoraManager)` integrate library model selection with ComfyUI. Their model controls also support random selection per queue run, optionally limited by base model.

## Save and restore generation metadata

- `Save Image (LoraManager)` saves images with generation metadata and supports [dynamic filename templates](./Save-Image-Filename-Templates).
- `Metadata Overwrite (LoraManager)` can supply explicit generation fields. Connect its output to a Save Image node's `METADATA` input to scope overrides to that save stage.
- `Load Image Metadata (LoraManager)` restores prompts, local model names, LoRAs, image dimensions, and sampling settings from supported image metadata. See the [node guide](https://github.com/willmiao/ComfyUI-Lora-Manager/blob/main/docs/load-image-metadata.md) for wiring and compatibility details.
- `Debug Metadata (LoraManager)` helps inspect collected generation metadata.

Save Image can include referenced embeddings in supported saved metadata and writes `engine: ComfyUI` when generating A1111-style parameters unless an engine was explicitly supplied.

## Prompt tools

`Text (LoraManager)` and `Prompt (LoraManager)` support tag autocomplete, prompt commands, and [wildcards](./Wildcards). Wildcard files are stored in LoRA Manager's settings directory rather than inside a model library.

## Hooks and advanced LoRA workflows

`Create Hook LoRA (LoraManager)` outputs selected LoRAs for ComfyUI hook pipelines. `Lora Stack Combiner (LoraManager)` combines stack values for compatible nodes. Additional utility nodes expose LoRA information, trigger words, and syntax-to-path conversion.

Legacy Anima LoRAs can be remapped for larger Anima layouts by the LoRA loaders. See [Anima LoRA block compatibility](https://github.com/willmiao/ComfyUI-Lora-Manager/blob/main/docs/anima-lora-compat.md).

## Third-party LoRA nodes

Third-party node authors can integrate with Send to Workflow, trigger-word synchronization, and execution-time trigger-word resolution through the [LoRA node adapter API](https://github.com/willmiao/ComfyUI-Lora-Manager/blob/main/docs/third-party-lora-node-integration.md).

## Related guides

- [Getting Started](./Getting-Started)
- [Recipes](./Recipes-Feature-Tutorial-–-ComfyUI-LoRA-Manager)
- [Workflow Library](./Workflow-Library)
- [Configuration](./Configuration)
