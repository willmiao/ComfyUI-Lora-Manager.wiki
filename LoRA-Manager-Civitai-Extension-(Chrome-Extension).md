## Overview

The **LoRA Manager Civitai Extension** is a Browser extension designed to work seamlessly with [LoRA Manager](https://github.com/willmiao/ComfyUI-Lora-Manager) to significantly enhance your browsing experience on [Civitai](https://civitai.com). With this extension, you can:

✅ **Instantly see which models are already present in your local library** (Free for all users)  
🔒 Download new models with a single click *(Supporters only)*  
🔒 Manage downloads efficiently with queue and parallel download support *(Supporters only)*

![Civitai Models page](https://github.com/willmiao/ComfyUI-Lora-Manager/blob/main/wiki-images/civitai-models-page.png)  

---

## Why Are Premium Features for Supporters Only?

I've personally found this tool incredibly useful and I'd love to share it with everyone. To support the ongoing development of LoRA Manager, most premium features of this extension are currently available to **Patreon/Ko-fi monthly supporters only**.

That said, the ability to instantly detect which models already exist in your local library is **free for all users** — a small gift back to the community.

LoRA Manager itself is completely free and open-source. I've invested a tremendous amount of time building it, with many more features planned. I genuinely want to keep improving LoRA Manager and contribute to the Stable Diffusion community. But without enough support, it's hard to keep this going.

Your support helps make all of this possible — thank you! ❤️

(_For those who previously supported me on Ko-fi with a one-time donation, I'll be sending out license keys individually as a thank-you._)


---

## Installation

### Supported Browsers & Installation Methods

| Browser            | Installation Method                                                                 |
|--------------------|-------------------------------------------------------------------------------------|
| **Google Chrome**   | [Chrome Web Store link](https://chromewebstore.google.com/detail/capigligggeijgmocnaflanlbghnamgm?utm_source=item-share-cb) |
| **Microsoft Edge**  | Install via Chrome Web Store (compatible)                                          |
| **Brave Browser**   | Install via Chrome Web Store (compatible)                                          |
| **Opera**           | Install via Chrome Web Store (compatible)                                          |
| **Firefox**         | <div id="firefox-install" class="install-ok"><a href="https://github.com/willmiao/lm-civitai-extension-firefox/releases/latest/download/extension.xpi">📦 Install Firefox Extension (reviewed and verified by Mozilla)</a></div>             |

For non-Chrome browsers (e.g., Microsoft Edge), you can typically install extensions from the Chrome Web Store by following these steps: open the extension’s Chrome Web Store page, click 'Get extension', then click 'Allow' when prompted to enable installations from other stores, and finally click 'Add extension' to complete the installation.

---

## 🔒 Privacy & Security

I understand concerns around browser extensions and privacy, and I want to be fully transparent about how the **LM Civitai Extension** works:

- ✅ **Reviewed and Verified**  
  This extension has been **manually reviewed and approved by the Chrome Web Store**. The Firefox version uses the **exact same code** (only the packaging format differs) and has passed **Mozilla’s Add-on review**.

- 🌐 **Minimal Network Access**  
  The only external server this extension connects to is:  
  **`https://willmiao.shop`** — used solely for **license validation**.

  It does **not collect, transmit, or store any personal or usage data**.  
  No browsing history, no user IDs, no analytics, no hidden trackers.

- 🔐 **Local-Only Model Detection**  
  Model detection and LoRA Manager communication all happen **locally** within your browser, directly interacting with your local LoRA Manager backend.

I value your trust and are committed to keeping your local setup private and secure. If you have any questions, feel free to reach out!

---

## Getting Started

### LoRA Manager Backend Setup

~~To let the extension work correctly, **LoRA Manager backend must have CORS headers enabled**.~~

> ✅ **Note:** Starting from **LoRA Manager v0.8.20** and **LM Civitai Extension v0.3.2**, this setup is no longer required.

- **Standalone Mode**:  
  ~~CORS headers are enabled by default. No extra steps required.~~

- **ComfyUI Mode**:  
  - **Web Version**:  
    ~~Add `--enable-cors-header` to your startup command, e.g.:~~
    ```bash
    python main.py --enable-cors-header
    ```
  - **Desktop Version**:  
   ~~Go to `Settings > Server-Config > Network`~~
   ~~In **Enable CORS header**, input:~~
    ```
    *
    ```  
    ~~Save the settings and restart ComfyUI.~~

---

## How to Use

After installing the extension, you'll automatically get a **14-day trial**.

When the extension is correctly installed and your license is valid:

- Open **Civitai**, and you'll see visual indicators added by the extension on model cards, showing:
  - ✅ Models already present in your local library  
  - ⬇️ A download button for models not in your library  

Clicking the download button adds the corresponding model version to the download queue, waiting to be downloaded. You can set up to **5 models to download simultaneously**.

### Visual Indicators Appear On:

- **Home Page** — Featured models  
- **Models Page**  
- **Creator Profiles** — If the creator has set their models to be visible  
- **Recommended Resources** — On individual model pages  

### Version Buttons on Model Pages

On a specific model page, visual indicators also appear on version buttons, showing which versions are already in your local library.

When switching to a specific version by clicking a version button:

- Clicking the download button will open a dropdown:
  - Download via **LoRA Manager**  
  - Download via **Original Download** (browser download)  

You can check **Remember my choice** to set your preferred default. You can change this setting anytime in the extension's settings.

![Civitai Model Page](https://github.com/willmiao/ComfyUI-Lora-Manager/blob/main/wiki-images/civitai-model-page.png)

---

## Model Download Location & LoRA Manager Settings

To use the **one-click download function**, you must first set:

- Your **Default LoRAs Root**  
- Your **Default Checkpoints Root**  

These are set within LoRA Manager's settings.

When everything is configured, downloaded model files will be placed in:  

`<Default_Models_Root>/<Base_Model_of_the_Model>/<First_Tag_of_the_Model>`


### Update: Custom Path Mapping (2025-07-17)  

A new configuration option now allows customizing how base models and Civitai tags map to directories when downloading models via the LM Civitai Extension.  

**Key details:**  
- Available in the latest nightly build  
- Configuration file: `path_mappings.yaml` (copy from `path_mappings.yaml.example`)  
- Includes detailed instructions and examples  
- Requires restart after editing  

> **Note:** A UI configuration interface will be added in a future update once the feature stabilizes. We welcome your feedback on this new functionality!  

The example file can be found in your LoRA Manager directory. Simply customize it to match your preferred directory structure.  

---

## Backend Port Configuration

If your **ComfyUI** or **LoRA Manager** backend is running on a port **other than the default 8188**, you must configure the backend port in the extension's settings.

After correctly setting and saving the port, you'll see in the extension's header area:  
- A **Healthy** status with the tooltip:  `Connected to LoRA Manager on port xxxx`


---

## Roadmap

The extension will evolve alongside **LoRA Manager** improvements. Planned features include:

- Support for **additional model types** (e.g., embeddings)  
- One-click **Recipe Import**  
- Display of in-library status for all resources in the **Resources Used** section of the image page  

**Stay tuned — and thank you for your support!**

---

