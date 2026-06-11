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
