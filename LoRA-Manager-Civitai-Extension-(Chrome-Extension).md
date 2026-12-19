# LM Civitai Extension

The **LM Civitai Extension** connects supported Civitai, CivArchive, and Genur.art pages to your LoRA Manager backend. It adds library status, download controls, recipe import, and ComfyUI integration without replacing the core application.

LoRA Manager and its custom nodes do not require the extension.

![Civitai model cards showing download actions and in-library status](./wiki-images/civitai-extension-cards.jpg)

**Jump to:** [Quick start](#quick-start) · [Everyday use](#everyday-use) · [Advanced and reference](#advanced-and-reference) · [Troubleshooting](#troubleshooting) · [Privacy and security](#privacy-and-security)

## Quick start

### 1. Install

| Browser | Installation |
| --- | --- |
| Google Chrome | [Chrome Web Store](https://chromewebstore.google.com/detail/capigligggeijgmocnaflanlbghnamgm) |
| Microsoft Edge, Brave, Opera | Install the Chrome Web Store version using the browser's Chrome-extension support |
| Firefox 142 or newer | [Mozilla-reviewed XPI](https://github.com/willmiao/lm-civitai-extension-firefox/releases/latest/download/extension.xpi) |

**License.** A **7-day full-feature trial** is available to eligible new users. Continued use after the trial requires a valid Supporter license. Monthly supporters and eligible one-time donors receive license access according to the support program. Open the **Pro** tab to view **License Status** and activate a key.

The **Help** tab contains the setup guide, release notes, support links, and extension/backend version information. The popup has **Downloads**, **Settings**, **Pro**, and **Help** tabs; use the header button to switch between light and dark themes. Firefox also provides a sidebar for a persistent download view.

### 2. Connect

1. Start LoRA Manager and make sure its page is reachable from the browser machine.
2. Click the LM Civitai Extension toolbar icon and open **Settings**.
3. Under **Backend Configuration**, enter **LoRA Manager Address** and click **Apply**.
4. Check that the status dot beside the extension name is green. Hover over it for connection details.

![Backend Configuration section of the extension Settings tab](./wiki-images/lm-extension-backend-settings.png)

Accepted address forms:

- `8188` connects to `127.0.0.1:8188`.
- `host:port` connects to another machine, for example `192.168.1.10:8188` or `comfy.lan:8188`.
- `https://host[:port]` connects to an HTTPS reverse proxy, for example `https://<pod-id>-8188.proxy.runpod.net`.

Enter only the scheme, host, and optional port—not a URL path. A bare hostname uses HTTP on port `8188`; an HTTPS address without a port uses `443`.

For a non-loopback host, click **Apply** and approve the browser's host-permission request. If you deny or later revoke it, return to **Settings** and click **Apply** again. HTTP and HTTPS origins need separate permissions.

For TLS reverse proxies, mTLS, SSH forwarding, or `socat`, see **Remote access, reverse proxy, and SSH** under [Advanced and reference](#advanced-and-reference).

### 3. Try it

Open a supported Civitai model page and click **Download via LM**. Use the **Downloads** tab to follow the queue. To save an image's resources, prompts, and parameters as a recipe, open a Civitai image page and click **Import as Recipe**.

Use a current LoRA Manager backend for the most complete support. **Help → Version Information** shows both versions and warns when the backend is outdated. See **Backend version compatibility** under [Advanced and reference](#advanced-and-reference).

## Everyday use

### Model cards and versions

On supported Civitai pages, model cards and model pages can show:

- **Available**: a blue download action sends the selected model/version to LoRA Manager.
- **In library**: a green check marks a model or version already in your library; a count can indicate multiple local versions.
- **Downloaded before**: a distinct download icon marks a version previously downloaded but not currently detected in the library.
- **Pending, queued, paused, or downloading**: the action reflects managed queue state and progress where Civitai supports it.

#### Model Versions dialog

Open **Model Versions** from either entry point:

- **Model card:** hover over the extension's library-status/download indicator and click **View all versions**.
- **Model page:** click the **View all versions** icon immediately before the version buttons.

The dialog summarizes the model's available versions and their library status. Depending on backend support, you can:

- Select multiple versions and click **Download Selected**.
- Use **Mark downloaded** or **Unmark downloaded** to keep downloaded-before tracking accurate.
- Use **Delete model** on an in-library version, then **Confirm?**, to delete that version from LoRA Manager. This changes your local library; review the confirmation carefully.

![Model Versions dialog with Select All, Download Selected, Mark downloaded, and Delete model actions](./wiki-images/civitai-model-versions-dialog.png)

#### Download via LM

On a model page, choose a version and click **Download via LM**. The button can change to states such as **Adding to queue…**, **Queued in LM**, **Paused in LM**, **Downloading…**, **In LoRA Manager**, or **Download other files via LM**.

![Civitai model page with version controls and Download via LM](./wiki-images/civitai-model-page-download.jpg)

When a version contains multiple files, **Select Model File** lets you select the files to queue. Files already in the library or already active/queued are marked and disabled where possible. Other versions already in your library remain available when you intentionally want another file or variant.

CivArchive supports library status and managed downloads too, but its cards and model pages do not provide all of Civitai's queue-state and multi-file-picker behavior.

#### Supported model types

Supported downloads include LoRA/LyCORIS/LoCon/DoRA, checkpoints, embeddings/textual inversion, workflows, wildcards, and supported Other Models such as VAE, upscalers, text encoders, CLIP/CLIP Vision, and ControlNet.

**Hypernetwork**, **Poses**, and **Aesthetic Gradient** resources are not supported. Enabling another library folder does not make these types downloadable.

### Downloads and queue

Open **Downloads** to manage active downloads, the queue, and history.

![LM Civitai Extension Downloads tab with queue and history controls](./wiki-images/lm-extension-download-queue.png)

- Set **Max Concurrent Downloads** to control parallel transfers.
- Use the toolbar to pause/resume the whole queue, retry failed or canceled items, or clear completed history.
- Active items support pause/resume, cancel, and **ReQueue**. ReQueue preserves available partial progress and returns the item to the queue.
- Queued items can be moved to the top or end, or canceled.
- History items can be retried or deleted. Destructive item actions use a second confirmation click.

The queue persists across browser restarts and synchronizes with a compatible backend. Supported version downloads initiated from the LoRA Manager Web UI can also be handed to the extension queue.

<details>
<summary><strong>Rate limits and queue/history reset</strong></summary>

When Civitai returns a compatible rate-limit response, the extension pauses affected downloads, shows an automatic-resume countdown, and resumes after the cooldown. This is separate from a manual queue pause.

Completed history can include the version, file size, status, and completion time.

Under **Settings → Data Management**, **Reset Queue** removes pending queue entries but does not stop active downloads. **Reset History** removes download history. Both require a second confirmation click and cannot be undone. **Include 'already exists' errors when clearing** controls whether those failed history entries are removed with completed items.

</details>

### Required components

On a supported Civitai model version, expand **Required Components** and click **Download All via LM**. This opens **Select components to download** rather than immediately downloading everything.

Review the linked components and bundled files, then click **Download Selected**. Already-in-library rows start unselected; unsupported or unavailable rows explain why they cannot be queued.

Components such as VAEs, text encoders, CLIP Vision, ControlNet, and upscalers require a compatible backend. In **LoRA Manager → Settings → Library**, enable Other Models, enable the specific subtype, and configure a default folder for it. See [Model Library](./Model-Library).

### Workflows and wildcards

Civitai and CivArchive workflow resources can be downloaded into LoRA Manager's Workflow Library from supported model cards, model pages, and image resources. Enable **Workflow Management** and configure **Workflow Library Folder** first. See [Workflow Library](./Workflow-Library).

Wildcard resources can be downloaded into the Wildcard Library. Enable **Wildcard Resource Management** and configure **Wildcard Library Folder** first. ZIP, TXT, YAML, and JSON wildcard artifacts are supported; archives are not extracted.

Some backends can accept a wildcard download but cannot provide interactive card/version library status. In that case, use **Download via LM** on the model page rather than relying on the versions dialog.

### Images and recipes

On a supported Civitai image page, **Resources Used** shows library status for referenced assets. Available resources can be queued individually, including supported Other Models, workflows, and wildcards.

Click **Import as Recipe** to save the image as a LoRA Manager recipe. The extension collects available resources, prompts, generation parameters, weights, tags, and source information. An imported image changes to **Already in Recipe Library**. See the [Recipes guide](./Recipes-Feature-Tutorial-–-ComfyUI-LoRA-Manager).

![Civitai image page Generation data panel with resource library status and prompt controls](./wiki-images/civitai-image-generation-panel.jpg)

Recipe status and one-click import also work on supported Civitai image cards in image grids, posts, collections, and user image listings. **Show indicators on image cards** controls this behavior. **Show indicators on model gallery images** separately controls recipe indicators in a model version's image gallery.

Genur.art listing cards can show the corresponding Civitai image's recipe status and offer one-click import.

<details>
<summary><strong>Automatic recipe downloads and re-imports</strong></summary>

Under **Settings → Import as Recipe**, choose whether a successful import should automatically queue:

- Missing LoRAs/LyCORIS.
- Missing checkpoints.
- Missing VAE, upscalers, text encoders, CLIP Vision, and ControlNet files.

The automatic options do not include workflows or wildcards; download those individually from **Resources Used** when needed.

When you re-import a supported recipe from LoRA Manager, the extension can retrieve fuller generation data from the source image page. It may open a temporary background Civitai tab for this purpose and closes only tabs it opened.

</details>

### Send image data to ComfyUI

On supported Civitai image pages, send icons beside **Prompt**, **Negative prompt**, and **Other metadata** can transfer data to the currently open ComfyUI workflow:

- **Send prompt to ComfyUI workflow** replaces text in a compatible target node.
- **Send negative prompt to ComfyUI workflow** does the same for negative prompt text.
- **Send generation params to ComfyUI workflow** maps supported values such as seed, steps, CFG, sampler, and scheduler to a generation-parameter target node.

If several targets are available, choose one under **Select target node** or use **Send to All**. A compatible workflow must already be open, and the workflow must contain suitable target nodes. Some parameters can be skipped when no matching widget exists. See [ComfyUI Integration](./ComfyUI-Integration) for workflow setup.

### CivArchive and removed models

On a CivArchive model page, the native download action can open **Download Options**:

- **Use Lora Manager** queues the model through LoRA Manager.
- **Direct Download** uses CivArchive's normal download.
- **Remember my choice** reuses the selected mode. Leave it unchecked if you want to choose each time.

![CivArchive Download Options with Use Lora Manager and Direct Download](./wiki-images/civarchive-download-options-menu.jpg)

If a model has been removed or is unavailable on Civitai, a supported page can offer **Open in CivArchive**. In popup download history, clicking a thumbnail opens Civitai; **Alt+click** opens the corresponding CivArchive page instead.

## Advanced and reference

These options are not required for a basic setup. Expand an item for details.

<details>
<summary><strong>Remote access, reverse proxy, and SSH</strong></summary>

For a hardened setup, front the backend with a TLS-terminating reverse proxy such as nginx, Caddy, or Traefik and use an `https://` address. The proxy can also enforce **mTLS**: import the client certificate into your browser, open `https://<host>:<port>/` in a browser tab once, and select the certificate when prompted. The browser can then reuse that choice for extension requests. The proxy's server certificate must be trusted by the browser.

SSH forwarding remains useful when you do not want to expose the backend directly:

```bash
ssh -N -T -L 127.0.0.1:8188:127.0.0.1:8188 user@REMOTE.HOST
```

The first `8188` is the local port used by the extension; the second is LoRA Manager's port on the remote machine. Add `-f` after verifying the tunnel if you want SSH to run in the background.

Alternatively, use [`socat`](https://www.dest-unreach.org/socat/):

```bash
socat TCP-LISTEN:8188,bind=127.0.0.1,fork TCP:REMOTE.IP.ADDRESS.HERE:8188
```

Thanks to **Temikus** for sharing the `socat` solution.

</details>

<details>
<summary><strong>Backend version compatibility</strong></summary>

| Feature | Minimum LoRA Manager version | Additional requirement |
| --- | --- | --- |
| Core extension integration | 1.1.4 | — |
| Recipe re-import through the extension | 1.2.2 | A compatible source image/page |
| Other Models downloads | 1.2.3 | Enable the model type and configure its folder |
| Bundled Required Components routing | 1.2.6 | Other Models support where applicable |
| Workflow downloads | 1.2.8 | **Workflow Management** and **Workflow Library Folder** |
| Wildcard downloads | 1.3.1 | **Wildcard Resource Management** and **Wildcard Library Folder** |

A feature can require a newer backend than the core integration. An outdated backend does not prevent unrelated supported features from working.

</details>

<details>
<summary><strong>Creator batch downloads</strong></summary>

On a supported Civitai creator page, click **Batch download**. The dialog can incrementally load the creator's catalog and provides:

- **Model type**, **Base model**, and **Availability** filters. Availability defaults to **Not in library**.
- Category chips with **Match selected** or **Exclude selected** behavior.
- A **Tag keyword** filter.
- **Select All**, **Clear All**, and **Load all**.
- A selection count and **Download selected** action.

Review the selection before queueing it. Only loaded, matching models are represented by the current selection.

</details>

<details>
<summary><strong>Display, shortcuts, and browsing preferences</strong></summary>

Under **Settings → Model Display Settings**:

- **Hide models already in library** hides local models on Civitai model browsing pages.
- **Hide model versions already been downloaded** hides version-specific cards whose version was downloaded before.

Toggle the first option with **Ctrl+Shift+H** on Windows/Linux or **Command+Shift+H** on macOS. Browser shortcut customization is available through the browser's extension-shortcuts page.

On **civitai.red**, the extension's **Mode** switcher provides **SFW**, **NSFW**, and **ALL** browsing-level presets.

</details>

<details>
<summary><strong>Auto organize models</strong></summary>

**Downloads → Auto Organize Models** can reorganize existing **LoRAs**, **Checkpoints**, or **Embeddings** according to your LoRA Manager settings.

This feature moves local files. Before clicking **Start Organization** and **Confirm & Start**:

- Try LoRA Manager's bulk auto-organization with a small batch first.
- Let active and queued downloads finish or clear them; organization requires an idle queue.
- Do not start another organization while one is running.

New downloads are blocked during organization, and the operation cannot be canceled after it starts. Progress counts processed, moved, skipped, and failed items. When failures occur, **Download Full Report** saves a detailed report.

</details>

<details>
<summary><strong>Where downloaded files are saved</strong></summary>

The extension sends downloads to LoRA Manager, which applies its own default roots, Download Root Rules, path templates, and filename templates.

Configure those rules in LoRA Manager rather than maintaining a separate path-mapping file for the extension. See [Downloading and Organizing Models](./Downloading-and-Organizing-Models).

</details>

## Troubleshooting

<details>
<summary><strong>The status dot is not green</strong></summary>

- Confirm that LoRA Manager is running and its address/port are correct.
- Test the address in a normal browser tab on the same machine.
- Check firewall and reverse-proxy routing.
- For a remote backend, click **Apply** again and approve the browser's host-permission request.
- For HTTPS, verify the certificate and any proxy authentication before retrying.

</details>

<details>
<summary><strong>Buttons or indicators disappeared</strong></summary>

Reload the supported Civitai/CivArchive/Genur.art tab after an extension update. If the problem remains, open **Help → Version Information** and check for an outdated backend. Site layout changes can also affect injected controls; report a reproducible page URL when asking for help.

</details>

<details>
<summary><strong>A model type cannot be downloaded</strong></summary>

- For Other Models, enable both Other Models management and the specific subtype, then configure its default root.
- For workflows or wildcards, enable their management option and configure the corresponding library folder.
- After changing backend settings, use **Retry** in the versions dialog where available.
- Check the **Backend version compatibility** table under Advanced and reference. Hypernetwork, Poses, and Aesthetic Gradient resources remain unsupported.

</details>

<details>
<summary><strong>Recipe import or re-import is incomplete</strong></summary>

Make sure the source page exposes generation data and at least one supported resource. Sign in on the same Civitai domain used by the source, and check that your browsing-level settings allow the image. Paywalled or early-access resources still require the necessary Civitai access.

</details>

<details>
<summary><strong>A remote address is rejected</strong></summary>

Use only `host`, `host:port`, or `https://host[:port]`. Remove URL paths, credentials, and unsupported schemes. If permission was revoked in browser settings, click **Apply** again after correcting the address.

</details>

## Privacy and security

Depending on the features you use, the extension communicates with:

- Supported Civitai and CivArchive pages, Genur.art, and their required services.
- Your configured LoRA Manager backend and LoRA Manager Web UI, locally or remotely.
- `https://willmiao.shop` for license services.

The extension does not include analytics or advertising trackers. Install it through the official Chrome Web Store or Mozilla-reviewed Firefox links above to obtain a reviewed build. Remote-backend access uses browser host permissions, allowing you to control which origins the extension may contact.

Review browser permission prompts carefully, use HTTPS on untrusted networks, and do not expose an unprotected LoRA Manager backend directly to the public internet.

## Support

- [LoRA Manager FAQ](./FAQ-(Frequently-Asked-Questions))
- [Troubleshooting](./Troubleshooting-Tips)
- [Extension releases](https://github.com/willmiao/lm-civitai-extension-firefox/releases)
- [中文指南](./Lora-Manager-浏览器插件)
