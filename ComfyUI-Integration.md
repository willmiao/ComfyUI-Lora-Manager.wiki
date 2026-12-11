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

## Send images to ComfyUI

A model example image or recipe preview can be sent directly to a built-in `Load Image`, `Load Image (Mask)`, or compatible custom image-input node. Use the paper-plane **Send image to workflow** action in the example gallery, media viewer, or recipe context menu.

To choose a persistent destination, right-click a target node and select **Mark as → Send Image Target**. Otherwise LoRA Manager detects compatible targets and asks when several are available. Remote images are downloaded into ComfyUI's input directory before the node widget is updated.

Video previews cannot be sent through this action, and it is unavailable in standalone-only mode.

## Trigger words and node labels

LoRA nodes can show and toggle trigger words associated with the selected models. Autocomplete marks LoRAs already present on a node as **Added** or **Off**; selecting an Off entry enables it in place.

ComfyUI's **Node LoRA Label** setting controls whether LoRA rows use file names or library model names. When model names are shown, autocomplete can match those titles as well as filenames.

Node-specific settings are in ComfyUI's own Settings dialog. LoRA Manager's **Settings → ComfyUI Nodes → Open ComfyUI Settings** provides a direct entry in plugin mode.

## Strength curves and block weights

In LoRA Loader and Lora Stacker, a row's LoRA info card can define a **Strength curve**. The curve changes that row's model strength over sampling progress while its CLIP strength remains fixed. Curves are saved in the workflow row only; they are not written into `<lora:...>` text, standard recipes, image metadata, or the model's library metadata.

The info card also provides **Block weights** for supported SD/SDXL U-Net and FLUX LoRA layouts. These values multiply the row's model and CLIP strengths for individual blocks or block groups; unspecified blocks use `1.00`, and `BASE` covers text encoders and other weights. Active block weights are represented by an `LBW=...` suffix in LoRA text, so unlike curves they can travel with copied LoRA syntax.

## Promoted widgets on subgraph nodes

When a supported widget input is promoted onto a subgraph node, its LoRA Manager editor remains available on the host node and stays synchronized with the inner node. This covers LoRA lists, trigger-word toggles, Text/Prompt inputs, Pool, Randomizer, and Cycler widgets. Values, activation state, and curve controls continue to work when editing from the outer graph.

Display-only metadata and LoRA-info widgets are not promoted as editable controls.

## Checkpoint and diffusion-model loaders

`Checkpoint Loader (LoraManager)` and `Unet Loader (LoraManager)` integrate library model selection with ComfyUI. Their model controls also support random selection per queue run, optionally limited by base model.

`Model Sampling Preset (LoraManager)` accepts a `MODEL` input and outputs steps, CFG, sampler, and scheduler for a sampler node. **Recommended** and **Custom** resolve the preset again from the actual model at execution, including when another node selects the model dynamically. **Manual** uses the current widget values without reading or writing presets.

If the model is not indexed or the selected preset is unavailable, the node uses its widget values and reports the fallback in the node status. Recommended values and custom overrides are edited from the model's details in LoRA Manager; see [Model Library](./Model-Library).

## Save and restore generation metadata

- `Save Image (LoraManager)` saves images with generation metadata and supports [dynamic filename templates](./Save-Image-Filename-Templates).
- `Metadata Overwrite (LoraManager)` can supply explicit generation fields. Connect its output to a Save Image node's `METADATA` input to scope overrides to that save stage.
- `Load Image Metadata (LoraManager)` restores prompts, local model names, LoRAs, image dimensions, and sampling settings from supported image metadata. See the [node guide](https://github.com/willmiao/ComfyUI-Lora-Manager/blob/main/docs/load-image-metadata.md) for wiring and compatibility details.
- `Debug Metadata (LoraManager)` helps inspect collected generation metadata.

Save Image can include referenced embeddings in supported saved metadata and writes `engine: ComfyUI` when generating A1111-style parameters unless an engine was explicitly supplied.

## Prompt tools

`Text (LoraManager)` and `Prompt (LoraManager)` support tag autocomplete, prompt commands, and [wildcards](./Wildcards). Manual wildcard files are stored in LoRA Manager's settings directory, while managed wildcard packs use their own library and activation settings.

A line whose first non-whitespace characters are `//` is treated as a comment and removed before prompt processing. This is useful for notes and section headings. An inline `//`, such as the one in a URL, remains ordinary prompt text.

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
