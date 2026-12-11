# Wildcards for Text and Prompt Nodes

`Text (LoraManager)` and `Prompt (LoraManager)` support `/wildcard` autocomplete and runtime wildcard expansion. Wildcards can come from two sources:

- **Manual files** placed in LoRA Manager's settings directory.
- **Managed resources** downloaded or imported into the Wildcards library and activated globally.

Both library management and activation are available in standalone and ComfyUI plugin mode. Autocomplete, the canvas quick panel, and runtime expansion require ComfyUI plugin mode.

## Manual wildcard files

Manual files live in the `wildcards/` directory inside LoRA Manager's settings folder. When you type `/wildcard` and no wildcard files exist yet, the autocomplete dropdown shows the exact folder path and lets you open it.

Manual files support `.txt`, `.yaml`, `.yml`, and `.json`. They are always included at runtime and are not individually activated or deactivated.

## Names and paths

A file at `wildcards/animals/cat.txt` becomes `__animals/cat__`.

Text files use one option per line:

```txt
# wildcards/color.txt
red
blue
green
```

Use it as `__color__`.

YAML and JSON files use nested keys that end in string arrays:

```yaml
# wildcards/colors.yaml
palette:
  warm:
    - red
    - orange
```

Use it as `__palette/warm__`.

The file extension is not part of the wildcard name. Folder names and nested keys become path segments.

## Managed wildcard resources

Enable **Settings → Library → Wildcard Resource Management** and configure the Wildcards library folder. The **Wildcards** page can then download CivitAI resources, import local artifacts, browse wildcard keys and candidate values, and use the standard folder, version, metadata, and bulk actions.

Managed resources support `.zip`, `.txt`, `.yaml`, `.yml`, and `.json`. ZIP archives are indexed without being extracted into the runtime wildcard directory. Downloading or importing a resource does not activate it automatically.

### Activation and key mapping

Activation is **global to the ComfyUI instance**, not scoped to a workflow or node. It affects subsequent autocomplete searches and executions. Activate resources from their cards, details, or bulk actions; only activated managed resources contribute values at runtime.

The original artifact stays in the Wildcards library. Activation does not copy, link, or extract it into the manual wildcard directory. Deactivating a resource retains its saved mapping for later reactivation.

An optional namespace can prefix every key in a resource. Aliases can rename keys, with single-entry resources also editable directly from the quick panel. For example, a `styles` namespace can turn `__color__` into `__styles/color__`. Exact key conflicts must be resolved by changing the mapping or deactivating the conflicting resource.

Disabling Wildcard Resource Management stops library scanning and downloads, but existing manual wildcards and already activated resources continue to work.

## Global Wildcards quick panel

In ComfyUI, open **Quick Actions → Global Wildcards** to:

- Search managed resources, manual keys, and wildcard keys.
- Inspect effective keys and preview candidate values.
- Copy `__key__` syntax.
- Activate or deactivate managed resources.
- Edit a resource namespace and, for single-entry resources, its alias.

Manual entries remain read-only and always active. Downloads, complex alias editing, and conflict repair belong in the full Wildcards manager. The panel and manager share the same global activation state.

## Related settings

Portable Mode and `LORA_MANAGER_SETTINGS_DIR` change the settings directory and therefore change where the manual `wildcards/` folder is located. The managed Wildcards library has its own folder setting. See [Configuration](./Configuration).

For prompt-node autocomplete settings and other canvas integration, see [ComfyUI Integration](./ComfyUI-Integration).
