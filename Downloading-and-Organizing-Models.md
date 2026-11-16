# Downloading and Organizing Models

LoRA Manager can download models from supported sources and organize both new downloads and existing library files.

## Supported sources

- **CivitAI:** paste a model or version URL into the download dialog, or use the optional browser extension.
- **CivArchive:** supported through the browser extension and related CivArchive integration.
- **Hugging Face:** repository and file links are supported. Configure an access token for gated or private repositories.
- **ModelScope:** repository and file links are supported.
- **OpenModelDB:** supported for Upscaler downloads and metadata.

TensorArt model pages can be linked as a metadata source, but TensorArt is not a general download or AI-enrichment source.

Add your CivitAI API key under **Settings → General** before using CivitAI downloads. Hugging Face access tokens and download options are managed in Settings as well.

## Download queue and backends

The download panel shows queued, active, completed, and failed items. The default backend is **Python (built-in)**. LoRA Manager also supports aria2 for users who prefer a dedicated external downloader; see the [aria2 guide](./Aria2-Download-Backend-(Experimental)).

Downloaded metadata is filled automatically for supported Hugging Face and ModelScope sources. Configuring an AI provider adds optional LLM-based enrichment; it is not required for that initial metadata. See [AI Provider Setup](./AI-Provider-Setup).

## Default roots

Choose a default root for each model type under **Settings → Library**. Downloads, imports, and moves use the applicable default when no more specific rule applies.

If CivitAI reports an unknown base model for a checkpoint-like download, **Unknown base model routing** chooses whether it goes to the checkpoint or diffusion-model root. The download dialog also lets you correct the target type when necessary.

## Download Root Rules

Under **Settings → Organization → Download Root Rules**, create ordered rules based on:

- Base model
- Tag

Rules are evaluated from top to bottom and the first match wins. Unmatched downloads use the default root. Rules are configured separately for LoRAs, checkpoints, diffusion models, and embeddings.

The download dialog shows the selected root and any matching rule. Routing follows the final download type, including when a checkpoint-like resource is routed to the diffusion-model library.

## Path templates

Download path templates organize files into subfolders. Depending on the model type, available values include:

- `{base_model}`
- `{first_tag}`
- `{author}`
- `{model_name}`
- `{version_name}`

Workflow downloads have their own template when Workflow Management is enabled.

`{first_tag}` can use your ordered [Priority Tags](./Priority-Tags-Configuration-Guide). A canonical tag and aliases make generated folder names more consistent.

Path templates affect organization below the selected root; Download Root Rules choose the root itself.

## Filename templates

**Settings → Organization → Filename Templates** controls downloaded filenames and optional batch renaming. Available placeholders include:

- `{model_name}`
- `{version_name}`
- `{base_model}`
- `{author}`
- `{first_tag}`
- `{hash_short}`
- `{original_name}`

Leave a template empty to keep original filenames for new downloads.

**Apply to Library Now** renames existing files of that type. This changes the relative paths seen by ComfyUI loaders, so existing workflows that reference old filenames may need updating. Applying an empty template restores recorded original filenames where available.

## Auto-Organize existing files

Use bulk selection and **Auto-Organize Selected** to apply the configured path organization to existing models. Workflow entries support Auto-Organize when Workflow Management is enabled.

Auto-Organize moves the model's LoRA Manager sidecar and preview data with it. Review your roots, path templates, and priority tags before organizing a large selection.

## Related guides

- [Model Library](./Model-Library)
- [Browser Extension](./LoRA-Manager-Civitai-Extension-(Chrome-Extension))
- [Workflow Library](./Workflow-Library)
- [Configuration](./Configuration)
