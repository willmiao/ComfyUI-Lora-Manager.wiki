# Frequently Asked Questions

## What should I try first when the interface or model data looks wrong?

Start with the least disruptive checks:

1. Update LoRA Manager and hard-refresh the browser page.
2. If files were added, moved, renamed, or deleted outside LoRA Manager, use **Refresh** on the affected page. You can refresh a single root or folder when possible.
3. If metadata or previews still look inconsistent after Refresh, use **Rebuild Cache** from that page's Refresh menu.

Rebuild Cache regenerates a category's cache from disk. It is not required for normal external file changes, and restarting the server is not a substitute for Refresh.

See [Troubleshooting](./Troubleshooting-Tips) for issue-reporting steps.

## How do I switch to the LoRA Manager nightly version?

LoRA Manager's nightly channel contains changes that have not yet reached a stable release. This is separate from a ComfyUI nightly build.

**Legacy ComfyUI Manager custom node:**

1. Open ComfyUI Manager and find **LoRA Manager**.
2. Click **Switch Ver.** and select **nightly**.

**Built-in ComfyUI Manager:**

1. Open **Extensions → Nodes Manager**.
2. Find **LoRA Manager** and click its version number.
3. Select **Nightly**.

You can switch back to the stable channel through the same interface.

Alternatively, open LoRA Manager's **Notifications → Updates**, select **Nightly**, and click **Update Now** to use its built-in updater.

Whichever method you use, restart as requested and hard-refresh the LoRA Manager page.

## Why does a CivitAI download report an invalid or missing API key, or an early-access restriction?

Check these possibilities:

- The CivitAI API key is missing or incorrect in LoRA Manager Settings.
- The model version is restricted to early access or another paid tier and your CivitAI account does not have access.
- CivitAI is rate-limiting requests; retry later or inspect the download status for details.

The browser extension can pause and resume compatible queued downloads during CivitAI rate limiting, but it cannot bypass model access restrictions.

## How can I find LoRAs that have not been sorted into folders?

For manually organized files, select the LoRA root in the folder tree. Files directly in that root are not inside a subfolder.

For files organized with a `{first_tag}` path template, models with no usable tags normally fall back to the configured unsorted/no-tags folder. See [Priority Tags](./Priority-Tags-Configuration-Guide) and [Downloading and Organizing Models](./Downloading-and-Organizing-Models).

## Can I connect a string input to the LoRA Loader's LoRA text widget?

No. The LoRA text widget maintains an interactive list of LoRAs, strengths, trigger-word state, and related widget data. It is not equivalent to a standard execution-time string input.

Use `LoRA Text Loader`, stack outputs, or the other LoRA Manager nodes when a workflow needs typed connections. See [ComfyUI Integration](./ComfyUI-Integration).

## Where are my recipes stored on disk?

If **Settings → Library → Recipes Storage Path** is empty, recipes are stored in the `recipes/` folder under the first LoRA root directory. For example:

```text
ComfyUI/models/loras/recipes/
```

If a custom Recipes Storage Path is configured, that directory is used instead.

After moving an installation, copy the recipe directory and configure the same storage path, then refresh the Recipes page. There is no longer a per-library Recipes Storage Path or an Active Library selector; multiple model roots still belong to one LoRA Manager library.

If the configured directory is temporarily unavailable, LoRA Manager can retain the existing recipe cache rather than pruning all entries. Restore the directory and refresh before assuming recipes were deleted.

## Do multiple ComfyUI instances share LoRA Manager settings?

Yes, by default. With Portable Mode off, instances use the platform's shared LoRA Manager configuration directory unless their settings directory is overridden.

To isolate instances, choose one of these approaches:

### Portable Mode

Set `LORA_MANAGER_PORTABLE=1` for one launch of each separate LoRA Manager installation. Settings and application data are stored inside that installation, and the portable flag is persisted in its `settings.json`.

```bat
set LORA_MANAGER_PORTABLE=1
..\python_embeded\python.exe -s ComfyUI\main.py --port 8188
```

The persisted flag applies to every instance launched from that same installation directory. To return it to shared storage, launch once with `LORA_MANAGER_PORTABLE=0`.

### A separate settings directory per instance

Set `LORA_MANAGER_SETTINGS_DIR` differently in each launch script:

```bat
set LORA_MANAGER_SETTINGS_DIR=C:\lm-data-instance-1
..\python_embeded\python.exe -s ComfyUI\main.py --port 8188
```

This works in plugin and standalone modes and takes precedence over Portable Mode. Standalone also accepts `--settings-path <DIR>`.

Use a different server port for concurrently running instances. After isolating settings, configure each instance's model roots, default roots, and Recipes Storage Path independently.

## How should I handle duplicate LoRA filenames?

The legacy A1111 syntax references LoRAs by filename only, so duplicate names in different subfolders are ambiguous.

You can either switch to full-path LoRA syntax or use the Doctor's conflict resolver to rename duplicates. See [LoRA Syntax and Duplicate Filenames](./LoRA-Syntax-and-Duplicate-Filenames) before renaming files used by existing workflows.

## Can I disable tag autocomplete in Prompt nodes?

Yes. Either:

1. Type `/noautocomplete` in the Prompt node and select the command, or
2. Disable **Enable Tag Autocomplete in Prompt Nodes** under **ComfyUI Settings → LoRA Manager**.

Both controls change the same setting. Slash commands such as `/character`, `/artist`, and `/emb` remain available when tag autocomplete is disabled.

## What information should I include in a bug report?

Open **Settings → About** and use **Copy** to copy the environment details as Markdown. Include reproduction steps, relevant backend errors, and browser-console errors where applicable.

Use the [bug report template](https://github.com/willmiao/ComfyUI-Lora-Manager/issues/new?template=bug_report.md). Redact API keys, access tokens, and other secrets before posting logs or settings.
