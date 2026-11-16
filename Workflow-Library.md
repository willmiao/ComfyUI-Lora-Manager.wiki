# Workflow Library

Workflow Management makes ComfyUI workflows a first-class LoRA Manager library alongside models and recipes. It is optional and disabled by default.

## Enable the library

1. Open **Settings → Library**.
2. Enable **Workflow Management**.
3. Set a single **Workflow Library Folder**.

This folder is managed exclusively by LoRA Manager; it is not shared with ComfyUI's built-in workflow list. When management is disabled, the Workflows page is hidden, the folder is not scanned, and CivitAI workflow resources cannot be linked or downloaded into the library.

## Supported entries

| Type | Behavior |
| --- | --- |
| `.json` | ComfyUI UI or API workflow document |
| `.zip` | Archive containing a workflow document or images with embedded workflows |
| `.png`, `.webp` | Workflow derived from metadata embedded in the image |

Entries can come from CivitAI downloads, **Create LM-managed workflow** in ComfyUI, or files placed in the configured folder followed by **Refresh**. There is no general file-upload form on the Workflows page.

## Browse and organize

The Workflows page provides cards, previews, a folder tree, search, filters, CivitAI metadata, and bulk operations. Where available, a base model is inferred from models referenced by the workflow; unknown local dependencies can leave it unspecified.

Use **Auto-Organize Selected** and the Workflow path template under **Settings → Organization** to organize workflow files. Sidecars move with their workflows.

## Work with ComfyUI

In ComfyUI plugin mode, LoRA Manager adds these commands to supported File, Graph, workflow-tab, and command-palette menus:

- **Create LM-managed workflow:** save the current graph into the workflow library.
- **Update LM-managed workflow:** write current canvas changes back to the managed entry.

Workflow card actions include:

- **Open in ComfyUI:** load the workflow into the running ComfyUI canvas.
- **Update from ComfyUI:** update the entry from its connected ComfyUI tab when that tab has unsaved changes.
- **Copy Workflow:** copy workflow JSON to the clipboard.
- **Restore Downloaded Version:** discard local changes and restore the downloaded source when a restorable source exists.
- Metadata refresh, CivitAI linking, preview replacement, content rating, move, and delete actions.

## Standalone limitations

**Copy Workflow** is the standalone transfer path. **Open in ComfyUI** and **Update from ComfyUI** require a connected ComfyUI instance and are not available from a standalone-only server.

Restore is unavailable for a locally created bare `.json` with no recorded downloadable source. Update from ComfyUI is available only when the library entry corresponds to the current graph in a connected tab and that graph has changes to write back.

## Browser extension

The LM Civitai Extension can download CivitAI and CivArchive workflow resources into this library. It requires a compatible LoRA Manager backend and Workflow Management to be enabled with a configured folder.

See the [Browser Extension guide](./LoRA-Manager-Civitai-Extension-(Chrome-Extension)) and [Configuration](./Configuration).
