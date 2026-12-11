# Using the Recipes Feature in ComfyUI LoRA Manager

The **Recipes** feature in LoRA Manager makes it easy to save, import, and reuse powerful LoRA combinations. Whether you're importing a generation from Civitai or saving your own custom setup, Recipes ensure you never lose track of the LoRAs and weights that work well together.

This guide explains how to use Recipes, with screenshots to help you follow along.

---

## What is a Recipe?

A **Recipe** is a combination of LoRAs with their specific weight settings, along with prompts and generation parameters. This feature is especially helpful because:

- We rarely use just one LoRA at a time.
- Some LoRAs work well together only under specific weights.
- Recipes make it easy to recreate or share these configurations.

---

## Importing Recipes from Civitai

You can import LoRA recipes from **Civitai** using an image or video file, or a media URL. Images can provide generation metadata; supported MP4/WebM videos can also supply an embedded ComfyUI workflow.

### 🔗 Method 1: Import via Image or Video URL

1. Go to Civitai and copy the URL of an image or video with metadata.
2. Open the **Recipes** tab in LoRA Manager.
3. Click **Import** > **Input URL**.
4. Paste the URL and click **Fetch Image**.
5. LoRA Manager will analyze the media and show you the LoRAs and generation settings it can recover.

![Import recipe via URL](./wiki-images/import-recipe-url.png)

6. Click **Download Missing LoRAs**, select a folder, and let LoRA Manager handle the downloads.

![Downloading missing loras](./wiki-images/recipe-download-missing.png)

7. The recipe is saved. You're ready to use it in your workflow.

---

### 🖼️ Method 2: Import via Image or Video File

1. Download a Civitai image or MP4/WebM video to your PC.
2. In the **Recipes** tab, click **Import** and select the media file.
3. LoRA Manager will extract the available metadata and display the LoRAs and settings it can recover.

For videos, LoRA Manager can recover a ComfyUI workflow from the video container or CivitAI's `meta.comfy` data. A video without generation metadata can still provide its workflow, but its recipe may contain fewer prompts or generation parameters. When a workflow is found, the recipe's workflow action can send it to ComfyUI.

![Recipe details](./wiki-images/recipe-detail.png)

---

## Sending Recipes to ComfyUI

A recipe can send its available LoRAs directly to a compatible ComfyUI node, skipping manual copy-paste.

1. Click **Send to Workflow** on a recipe card.
2. Choose a compatible target node.
3. Append or replace the node's LoRA list as needed.

This action applies the recipe's LoRAs and weights. It does not automatically rebuild the entire generation workflow.

![Send recipe to workflow](./wiki-images/recipe-send-to-workflow.png)

When a recipe includes a saved or imported workflow, use its workflow action to send that workflow to ComfyUI separately.

---

## Saving Your Own Recipes

Right-click a LoRA in a compatible LoRA Manager node and choose:

- **Save Recipe** to save the active LoRA configuration, weights, prompts, and available generation settings.
- **Save Recipe with Workflow** to also save the current ComfyUI workflow with the recipe.

![Save recipe](./wiki-images/recipe-save.png)

Recipes imported from supported images and MP4/WebM videos can retain an embedded source workflow when one is available. Recipe cards show a workflow badge, and the **Has Workflow** filter finds recipes with this attachment.

---

## Managing Recipes

### 🖊️ Edit Recipe Names & Tags
- Click the pencil icon to rename or tag your recipe for easier searching.

---

### 🔁 Reconnect Deleted LoRAs
- If a LoRA used in a recipe was deleted, it will appear as **deleted**.
- Click the **"deleted"** badge to reconnect it.

![Reconnect deleted loras](./wiki-images/recipe-reconnect-deleted.png)

---

### 📂 View All LoRAs in a Recipe

- Click **View all LoRAs in this recipe** to inspect them on the **LoRAs** page.

![View all loras in a recipe](./wiki-images/recipe-view-loras.png)

---

### 📘 View All Recipes Using a LoRA

- When viewing a LoRA detail page, go to the **Recipes** tab.
- Click **View All in Recipes** to see where it's used.

![Recipes tab of a lora](./wiki-images/lora-recipes-tab.png)

---

## Batch Import, Re-import, Copy, and Share

- **Batch Import** accepts image URLs or local file paths, one per line, or a directory of images. Directory imports can include subdirectories, apply common tags, and skip images without LoRA metadata.
- **Re-import from Source** refreshes a recipe from its recorded source URL when available. For supported legacy video recipes, this can also recover a workflow that an earlier import did not store.
- **Copy Recipe Syntax** copies the recipe's available LoRA entries and strengths. The copy action beside an individual LoRA in the recipe details copies only that entry.
- **Share Recipe** downloads the recipe's media file. Image recipes saved with native recipe metadata can be imported by another LoRA Manager installation.

---

## Advanced Features

### 📑 Metadata Types Supported

LoRA Manager supports three metadata formats:

1. **Native Recipe Metadata** – Embedded via the Share button in LoRA Manager.
2. **Civitai On-Site Metadata** – Use Filters: "Made On-Site" + "Metadata Only".
3. **Forge / A1111 Metadata** – Supported formats from Civitai plugins.

---

### 🧹 Find and Remove Duplicate Recipes

- Click **Find Duplicates** to scan and batch delete duplicates.
- You'll be notified if duplicates are detected during import.

![Find duplicates](./wiki-images/recipe-find-duplicates.png)

---

### 🔗 Source Tracking

- Recipes imported via URL now store the original Civitai link.
- You can click to view the source or manually edit it in recipe settings.

![Recipe source url](./wiki-images/recipe-source-path.png)

---

## Summary

Recipes let you:

- Import generation metadata from Civitai.
- Automatically fetch missing LoRAs.
- Save and reuse powerful LoRA combinations.
- Send everything directly to your ComfyUI workflow.

Try it out today, and bring consistency and efficiency to your creative process!

---
