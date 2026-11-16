A utility script to revert leftover `-{4bit-hash}` hash suffixes that LoRA Manager's old duplicate filename resolver appended to filenames.

**Example:** `my_lora-a3f7.safetensors` → `my_lora.safetensors`

With full-path LoRA syntax (`<lora:relative/path/name:1.0>`) now available, these suffixes are unnecessary and can be cleaned up.

## Usage

```bash
# Detect only (dry-run, default) — shows what would be renamed
python scripts/restore_suffixed_filenames.py

# Detect + restore (with confirmation prompt)
python scripts/restore_suffixed_filenames.py --apply

# Skip confirmation prompt
python scripts/restore_suffixed_filenames.py --apply --yes
```

The script scans all model folders configured in LoRA Manager settings (loras, checkpoints, embeddings, unet, etc.) and identifies files matching the suffix pattern.

## Safety

- **Skips** files whose original name already exists in the same directory — those are likely from download conflicts, not the old resolver.
- **Dry-run by default** — no files are modified unless `--apply` is passed.
- **Sidecar files** (`.metadata.json`) and preview images are renamed alongside the model file.

## After Restoring

Run **Refresh** on each affected library page so LoRA Manager can reconcile the renamed files and sidecars. Use **Rebuild Cache** only if the affected category still looks inconsistent after Refresh.

## Source

`scripts/restore_suffixed_filenames.py` in the [main repository](https://github.com/willmiao/ComfyUI-Lora-Manager).
