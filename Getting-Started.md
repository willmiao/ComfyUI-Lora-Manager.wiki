# Getting Started

LoRA Manager runs as a ComfyUI custom node package or as a standalone application. Both modes provide the same browser-based model and recipe library; ComfyUI workflow integration requires plugin mode or a running ComfyUI instance.

## Install for ComfyUI

### ComfyUI Manager (recommended)

1. Open **ComfyUI → Manager → Custom Node Manager**.
2. Search for `lora-manager` and install **ComfyUI LoRA Manager**.
3. Restart ComfyUI and refresh the browser page.

### Manual installation

Clone the repository into ComfyUI's `custom_nodes` directory and install its Python dependencies:

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/willmiao/ComfyUI-Lora-Manager.git
cd ComfyUI-Lora-Manager
pip install -r requirements.txt
```

Restart ComfyUI after installation.

## Install standalone

### Windows portable package

1. Download and extract the [latest portable package](https://github.com/willmiao/ComfyUI-Lora-Manager/releases/latest/download/lora_manager_portable.7z).
2. Run `run.bat` inside the extracted package.
3. Open [http://localhost:8188/loras](http://localhost:8188/loras).

To use another port, edit the `--port` argument in `run.bat`.

### From source

```bash
git clone https://github.com/willmiao/ComfyUI-Lora-Manager.git
cd ComfyUI-Lora-Manager
pip install -r requirements.txt
python standalone.py
```

Use `python standalone.py --host 127.0.0.1 --port 9000` to change the listening address or port.

## Configure model folders

### ComfyUI plugin mode

LoRA Manager uses the model folders configured by ComfyUI, including folders supplied through ComfyUI's `extra_model_paths.yaml`.

LoRA Manager's **Extra Folder Paths** setting is different: it adds folders that only LoRA Manager can see. Use it when you want to browse a large library without adding all of its files to ComfyUI's own model lists.

### Standalone mode

1. Open **Settings → Model Paths**.
2. Add the root folders for your LoRAs, checkpoints, diffusion models, and embeddings.
3. Enable and configure any optional Other Models folders you want to manage.
4. Save the settings and restart the standalone server when prompted.

Portable Mode controls where LoRA Manager stores its own settings and data; it does not choose your model folders. See [Configuration](./Configuration) for storage options.

## Configure downloads

For CivitAI downloads, create an API key in your CivitAI account settings and add it under **LoRA Manager Settings → General**. Save the settings before downloading.

Hugging Face and ModelScope links can be pasted into the download dialog. Gated or private Hugging Face repositories also require a Hugging Face access token in Settings.

## Open the manager

- In ComfyUI, click **Launch LoRA Manager** in the menu.
- Or open [http://localhost:8188/loras](http://localhost:8188/loras), replacing the host and port if your server uses different values.

## Add a model to a workflow

1. Add `Lora Loader (LoraManager)` or another compatible LoRA Manager loader node to your ComfyUI workflow.
2. Find the model in LoRA Manager.
3. Use **Send to ComfyUI** to choose a compatible target node. Alternatively, copy the LoRA syntax and paste it into the LoRA Manager node's text input.
4. Review the selected strengths and trigger words, then run the workflow.

LoRA tags such as `<lora:name:1.0>` are read by LoRA Manager's own nodes, not by a standard `CLIP Text Encode` node. See [LoRA Syntax and Duplicate Filenames](./LoRA-Syntax-and-Duplicate-Filenames) for path formats and duplicate-name handling.

## Keep the library in sync

- Use **Refresh** after adding, moving, or removing files outside LoRA Manager.
- Use the Refresh menu to scan one model root, or a folder's context menu to scan only that folder.
- Use **Rebuild Cache** only when a category's cache is inconsistent or damaged. A rebuild is not required for normal file additions.
- Restarting the server restores cached data; it does not replace Refresh for detecting external file changes.

## Next steps

- [Model Library](./Model-Library)
- [Downloading and Organizing Models](./Downloading-and-Organizing-Models)
- [Recipes](./Recipes-Feature-Tutorial-–-ComfyUI-LoRA-Manager)
- [Workflow Library](./Workflow-Library)
- [ComfyUI Integration](./ComfyUI-Integration)
- [FAQ](./FAQ-(Frequently-Asked-Questions)) and [Troubleshooting](./Troubleshooting-Tips)
