# 📘 Using the Recipes Feature in ComfyUI LoRA Manager

The **Recipes** feature in LoRA Manager makes it easy to save, import, and reuse powerful LoRA combinations. Whether you're importing a generation from Civitai or saving your own custom setup, Recipes ensure you never lose track of the LoRAs and weights that work well together.

This guide explains how to use Recipes, with screenshots to help you follow along.

---

## 📌 What is a Recipe?

A **Recipe** is a combination of LoRAs with their specific weight settings, along with prompts and generation parameters. This feature is especially helpful because:

- We rarely use just one LoRA at a time.
- Some LoRAs work well together only under specific weights.
- Recipes make it easy to recreate or share these configurations.

---

## 📥 Importing Recipes from Civitai

You can import LoRA recipes from images on **Civitai** using either an image file or a URL.

### 🔗 Method 1: Import via Image URL

1. Go to Civitai and copy the URL of an image with metadata.
2. Open the **Recipes** tab in LoRA Manager.
3. Click **Import** > **Input URL**.
4. Paste the URL and click **Fetch Image**.
5. LoRA Manager will analyze the image and show you all the LoRAs used.

![Import recipe via URL](https://github.com/willmiao/ComfyUI-Lora-Manager/blob/main/wiki-images/import-recipe-url.png)

6. Click **Download Missing LoRAs**, select a folder, and let LoRA Manager handle the downloads.

![Downloading missing loras](https://github.com/willmiao/ComfyUI-Lora-Manager/blob/main/wiki-images/recipe-download-missing.png)

7. The recipe is saved. You're ready to use it in your workflow.

---

### 🖼️ Method 2: Import via Image File

1. Download a Civitai image (with embedded metadata) to your PC.
2. In the **Recipes** tab, click **Import** and select the image.
3. LoRA Manager will extract the metadata and display all LoRAs and settings used.

![Recipe details](https://github.com/willmiao/ComfyUI-Lora-Manager/blob/main/wiki-images/recipe-detail.png)

---

## 🚀 Sending Recipe to ComfyUI

In the latest version, you can now **send a recipe directly to your ComfyUI workflow**, skipping the manual copy-paste.

1. Click the **Send to Workflow** button on a recipe card.
2. It will populate the **LoRA Loader** node with all LoRAs and weights.

![Send recipe to workflow](https://github.com/willmiao/ComfyUI-Lora-Manager/blob/main/wiki-images/recipe-send-to-workflow.png)

---

## 🧠 Saving Your Own Recipes

You can also save custom recipes directly from your workflow.

### 🧩 Method 1: Save from LoRA Loader Node

1. Right-click any LoRA in your **LoRA Loader** node.
2. Click **Save Recipe**.
3. Your active LoRA configuration (names + weights) will be saved.

![Save recipe](https://github.com/willmiao/ComfyUI-Lora-Manager/blob/main/wiki-images/recipe-save.png)

---

## ✏️ Managing Recipes

### 🖊️ Edit Recipe Names & Tags
- Click the pencil icon to rename or tag your recipe for easier searching.

---

### 🔁 Reconnect Deleted LoRAs
- If a LoRA used in a recipe was deleted, it will appear as **deleted**.
- Click the **"deleted"** badge to reconnect it (after re-downloading).

![Reconnect deleted loras](https://github.com/willmiao/ComfyUI-Lora-Manager/blob/main/wiki-images/recipe-reconnect-deleted.png)

---

### 📂 View All LoRAs in a Recipe

- Click **View all LoRAs in this recipe** to inspect them on the **LoRAs** page.

![View all loras in a recipe](https://github.com/willmiao/ComfyUI-Lora-Manager/blob/main/wiki-images/recipe-view-loras.png)

---

### 📘 View All Recipes Using a LoRA

- When viewing a LoRA detail page, go to the **Recipes** tab.
- Click **View All in Recipes** to see where it's used.

![Recipes tab of a lora](https://github.com/willmiao/ComfyUI-Lora-Manager/blob/main/wiki-images/lora-recipes-tab.png)

---

## 🔍 Advanced Features

### 📑 Metadata Types Supported

LoRA Manager supports three metadata formats:

1. **Native Recipe Metadata** – Embedded via the Share button in LoRA Manager.
2. **Civitai On-Site Metadata** – Use Filters: "Made On-Site" + "Metadata Only".
3. **Forge / A1111 Metadata** – Supported formats from Civitai plugins.

---

### 🧹 Find and Remove Duplicate Recipes

- Click **Find Duplicates** to scan and batch delete duplicates.
- You'll be notified if duplicates are detected during import.

![Find duplicates](https://github.com/willmiao/ComfyUI-Lora-Manager/blob/main/wiki-images/recipe-find-duplicates.png)

---

### 🔗 Source Tracking

- Recipes imported via URL now store the original Civitai link.
- You can click to view the source or manually edit it in recipe settings.

![Recipe source url](https://github.com/willmiao/ComfyUI-Lora-Manager/blob/main/wiki-images/recipe-source-path.png)

---

## ✅ Summary

Recipes let you:

- Import generation metadata from Civitai.
- Automatically fetch missing LoRAs.
- Save and reuse powerful LoRA combinations.
- Send everything directly to your ComfyUI workflow.

Try it out today, and bring consistency and efficiency to your creative process!

---
