## FAQ

### Q: I'm getting strange errors, previews aren't showing, or model data looks wrong. What should I try first?

**A:** Try **Rebuild Cache** — it's the first thing to check when things go wrong.

LoRA Manager uses a caching system to pre-process model metadata, which dramatically improves startup speed and overall performance. Instead of scanning and parsing every file on each load, the cache serves previously collected data.

The cache can become stale in a few common scenarios:

- You manually edited `.metadata.json` files alongside your models.
- You changed the model directory structure, moved files, or added/removed models externally.
- The cache has been running for an extended period without a refresh.

When this happens, it can produce confusing symptoms — odd error messages, missing previews, incorrect thumbnails, or models not appearing where they should. Before asking for help or diving into logs, try rebuilding the cache first.

**To rebuild the cache:**

On the **LoRAs**, **Checkpoints**, **Embeddings**, or **Recipes** page, locate the **Refresh** button. Click the **caret icon (▾)** next to it — this opens a dropdown with additional actions. The second option, **Rebuild Cache**, will clear and fully regenerate the cache for that category from scratch.

Rebuild the cache on each affected page individually. No server restart is needed.

---

### Q: How do I switch to the nightly version?

**A:** Some features, fixes, or improvements may only be available in the nightly version. If you'd like to try them before the next release, you can switch from the stable release to the nightly channel.

The steps depend on which version of ComfyUI Manager you're using:

**If you're using the legacy custom node version:**

1. Open **ComfyUI Manager**.
2. Search for **LoRA Manager**.
3. Click **Switch Ver.** and select **nightly** from the options.

**If you're using the new built-in Manager:**

1. In ComfyUI, click **Extensions** to open **Nodes Manager**.
2. Search for **LoRA Manager**.
3. Click the version number under the **Version** column.
4. Select **Nightly** from the dropdown.

Once switched, the nightly version will be pulled and installed. You can switch back to the stable release at any time using the same steps.

---

### Q: Why am I getting the error message "Invalid or missing CivitAI API key, or early access restriction" when trying to download models?

**A:** This error usually occurs for one of the following reasons:

- You haven't set your CivitAI API key correctly.
- You're trying to access a model that is currently restricted to early access users, and your account doesn't have the required permissions.

Make sure your API key is entered correctly in the settings, and check the model's access status on CivitAI.

---

### Q: Can I quickly see which LoRAs I haven't sorted into a folder yet?

**A:** There's no dedicated "unsorted" filter (and it's not planned), but you can find them using the existing folder tree on the left sidebar.

- **If you use Priority Tags** with a path template like `/{model_type}/{first_tag}` — open the `no tags` folder. That's where models land when nothing in your priority list matches their tags.
- **If you organize manually** — click your root LoRAs directory in the folder tree. Any model file sitting directly there (not inside a subfolder) hasn't been moved into a folder yet.

---

### Q: Can I connect a string to the input widget of the LoRA Loader node?

**A:** No, you can't. The widget behaves very differently from a standard input.

The input widget in the LoRA Loader node is designed for quick referencing of available LoRAs and displaying a visual interface for users to easily view and control them. A key feature is that changes made in the widget are instantly detected by the node—without needing to run the workflow.

In contrast, a standard input only provides its value when the workflow is actually executed.

---

### Q: Where are my recipes stored on disk?

**A:** It depends on whether you've set a custom Recipes Storage Path.

**If you haven't set a custom path** — recipes are stored in the `recipes/` folder under the first LoRA root directory (alphabetically). For example:

```
ComfyUI/models/loras/recipes/
```

**If you've set a custom path** (Settings → Recipes Storage Path) — recipes are stored at whatever path you specified.

**Migrated ComfyUI and can't find your recipes?** Look for the `recipes/` folder under the LoRA root in your old ComfyUI installation, then copy the entire folder to the corresponding LoRA root in your new setup. If you were using a custom path, make sure that path still exists and is correctly set in your new environment.

**Recipes disappeared after you changed libraries or instances?** Nothing was deleted in that case. The Recipes Storage Path is stored **per library**, so if the library you are now on has no path of its own, LoRA Manager falls back to the `recipes/` folder under the first LoRA root (alphabetically) and finds nothing there. To recover:

1. Switch back to the library that has your original Recipes Storage Path, or set the correct path again in **Settings → Recipes Storage Path**.
2. Restart ComfyUI, or use **Rebuild Cache** on the Recipes page (the caret ▾ next to **Refresh**), to rescan the folder.
3. To confirm which folder was scanned, look for the `Recipe scan directory: <path>` line in the backend log at startup.

If the scan finds nothing while the stored cache still holds your recipes, LoRA Manager deliberately keeps that cache instead of overwriting it, and logs `Recipe cache prune skipped: ...`. That is a safety net, not an error — it means your data is still recoverable once the folder is back in place.

---

### Q: I run multiple ComfyUI instances with different model directories. Do they share LoRA Manager settings?

**A:** Yes. With Portable Mode off (the default), all instances share the same cache and settings. On Linux that is `~/.config/ComfyUI-LoRA-Manager/`, on Windows `%APPDATA%\ComfyUI-LoRA-Manager`. This means one instance may show models from another instance's directories until you manually refresh the model list.

To isolate them, pick one of these options:

**Option 1: Portable Mode (simplest).** Run each instance once with the environment variable set, for example in a Windows launch .bat:

```bat
set LORA_MANAGER_PORTABLE=1
..\python_embeded\python.exe -s ComfyUI\main.py --port 8188
```

When set, LoRA Manager stores `settings.json`, cache, wildcards and backups inside the plugin's own repository directory instead of the shared user configuration folder. It also writes `use_portable_settings: true` into that settings.json, so the mode persists and you only need the variable once. Each install keeps its own database and settings.

> **Heads up:** because the flag is written into the plugin's own `settings.json`, it applies to **every** instance that runs from that same plugin folder — not just the one you launched with the variable. If you share one ComfyUI install, use Option 2 instead.

**To go back to the shared settings directory**, set the variable to `0` for one run. This clears the persisted flag, so later runs without the variable stay shared:

```bat
set LORA_MANAGER_PORTABLE=0
..\python_embeded\python.exe -s ComfyUI\main.py --port 8188
```

After that first run you can remove the line again.

**Option 2: Pin a settings directory per instance.** Set a different `LORA_MANAGER_SETTINGS_DIR` in each launch script. This works in both ComfyUI plugin mode and standalone mode:

```bat
set LORA_MANAGER_SETTINGS_DIR=C:\lm-data
..\python_embeded\python.exe -s ComfyUI\main.py --port 8188
```

settings.json, cache/, wildcards/, backups/, logs/ and stats/ all resolve under that directory, and the override takes precedence over Portable Mode and the platform config folder. (Standalone mode also accepts `--settings-path <DIR>`, which does exactly the same.)

Notes:
- After switching, check in LoRA Manager Settings that each instance's model root folders point at its own models directories.
- **Also check the Recipes Storage Path.** Like the model root folders, it is stored **per library**, so switching to a library that has no path of its own quietly falls back to the `recipes/` folder under the first LoRA root (alphabetically). If your recipes look empty after a switch, they are probably still in the library you were using before — see the entry above, **"Where are my recipes stored on disk?"**. When you are seeing no recipes, the backend log also prints a `Recipe scan directory: <path>` line at startup that tells you which folder was actually scanned.
- If you run both instances at the same time, give them different ports, for example `--port 8188` and `--port 8189`.

***

### Q: I'm getting duplicate filename warnings. How can I fix this?

**A:** When using the legacy (A1111) LoRA syntax format, LoRA tags reference models by file name only, so file names must be unique across all subfolders of your LoRA directory.

You can either switch to full path syntax, or use the Doctor's conflict resolver to rename the duplicates. See [LoRA Syntax and Duplicate Filenames](./LoRA-Syntax-and-Duplicate-Filenames) for details.

---

### Q: Can I disable the tag autocomplete in the Prompt (LoraManager) node?

**A:** Yes, you can turn it off in either of these ways:

1. **Use a command in the node** - type `/noautocomplete` in the prompt field. Just typing `/no` is enough for it to appear in the suggestions; select it to turn autocomplete off.
2. **Disable it in settings** - go to **ComfyUI Settings → Lora Manager**, find **Enable Tag Autocomplete in Prompt Nodes**, and turn it off.

Both methods control the same setting, so either one works. Slash commands like `/character`, `/artist`, or `/emb` still work even when tag autocomplete is disabled.
