# LM Civitai Extension

The **LM Civitai Extension** connects Civitai and CivArchive to your LoRA Manager backend. It adds library status, download controls, recipe import, and workflow download actions to supported pages.

The extension is optional. The core LoRA Manager application and custom nodes do not require it.

![Civitai Models page](./wiki-images/civitai-models-page.png)

## Installation

| Browser | Installation |
| --- | --- |
| Google Chrome | [Chrome Web Store](https://chromewebstore.google.com/detail/capigligggeijgmocnaflanlbghnamgm) |
| Microsoft Edge, Brave, Opera | Install the Chrome Web Store version using the browser's Chrome-extension compatibility |
| Firefox | [Mozilla-reviewed XPI](https://github.com/willmiao/lm-civitai-extension-firefox/releases/latest/download/extension.xpi) |

A new installation receives a **7-day full-feature trial**. Continued use after the trial requires a valid Supporter license. Monthly supporters and eligible one-time donors receive license access according to the support program.

## Connect to LoRA Manager

Open the extension settings, update **LoRA Manager Address**, and click **Apply**.

- A bare port such as `8188` connects to `127.0.0.1` on that port.
- `host:port` connects to another host on your network, for example `192.168.1.10:8188` or `comfy.lan:8188`.
- `https://host[:port]` supports an HTTPS reverse proxy, including setups that require their own authentication layer. For example, a cloud provider may expose an address such as `https://<pod-id>-8188.proxy.runpod.net`.

For a non-loopback host, the browser requests permission to contact that host when you save the address. If you deny the permission, the extension cannot connect to it.

A healthy connection shows the configured backend in the extension status. The LoRA Manager server must be running and reachable from the browser machine.

For a hardened setup, front the backend with a TLS-terminating reverse proxy such as nginx, Caddy, or Traefik and use an `https://` address. The proxy can also enforce **mTLS**: import the client certificate into your browser, open `https://<host>:<port>/` in a browser tab once, and select the certificate when prompted. The browser can then reuse that choice for extension requests. The proxy's server certificate must be trusted by the browser.

Older extension versions that only support loopback addresses can use a local tunnel. SSH forwarding also remains useful when you do not want to expose the backend directly:

```bash
ssh -N -T -L 127.0.0.1:8188:127.0.0.1:8188 user@REMOTE.HOST
```

The first `8188` is the local port used by the extension; the second is LoRA Manager's port on the remote machine. Add `-f` after verifying the tunnel if you want SSH to run in the background.

Alternatively, use [`socat`](https://www.dest-unreach.org/socat/):

```bash
socat TCP-LISTEN:8188,bind=127.0.0.1,fork TCP:REMOTE.IP.ADDRESS.HERE:8188
```

Thanks to **Temikus** for sharing the `socat` solution.

## Model status and downloads

On supported Civitai and CivArchive pages, the extension can show:

- Whether a model or version is already in your LoRA Manager library.
- Queue, pause, download progress, and completed status for managed downloads.
- A **Download via LM** action on model pages and supported model cards.
- Version and file selection, including multiple files where available.

Files already in the library or already queued are marked and excluded from duplicate selection where possible. The queue supports parallel downloads and persists its state across browser restarts.

When CivitAI rate-limits a compatible queue, the extension can pause during the cooldown and resume afterward. This requires a LoRA Manager backend that provides structured rate-limit responses.

## Required Components

On supported model versions, **Download All via LM** in the Required Components area queues associated components and bundled files.

Components such as VAEs and Text Encoders require a compatible LoRA Manager backend and the corresponding Other Models folders to be enabled and configured. See [Model Library](./Model-Library).

## Creator batch downloads

Supported creator pages can queue models in bulk. Category chips and tag include/exclude filters help narrow the selection before adding items to the queue.

## Hide models already in the library

Enable **Hide models already in library (Beta)** in the extension settings, or toggle it with:

- Windows/Linux: **Ctrl+Shift+H**
- macOS: **Command+Shift+H**

## Image resources and Recipes

The Resources Used area on supported image pages shows library status for referenced assets.

The extension can:

- Import the image as a LoRA Manager recipe.
- Queue missing LoRAs, checkpoints, and supported Other Models referenced by the image.
- Use page generation data to improve recipe import and re-import when public image metadata is incomplete.

See the [Recipes guide](./Recipes-Feature-Tutorial-–-ComfyUI-LoRA-Manager).

![Civitai Image Page](./wiki-images/civitai-image-page.jpg)

## Workflow downloads

Civitai and CivArchive workflow resources can be downloaded into LoRA Manager's Workflow Library from supported model cards, model pages, and image resources.

This requires:

- LoRA Manager 1.2.8 or newer, or a compatible newer backend.
- **Workflow Management** enabled.
- A configured **Workflow Library Folder**.

See [Workflow Library](./Workflow-Library).

## Download organization

The extension sends downloads to LoRA Manager, which applies its own default roots, Download Root Rules, path templates, and filename templates.

Configure those rules in LoRA Manager rather than maintaining a separate path-mapping file for the extension. See [Downloading and Organizing Models](./Downloading-and-Organizing-Models).

## Privacy and security

The extension communicates with:

- The Civitai or CivArchive pages you visit and their required services.
- Your configured LoRA Manager backend, locally or remotely.
- `https://willmiao.shop` for license validation.

The extension does not include analytics or advertising trackers. Remote-backend access uses browser host permissions so you can approve the hosts the extension may contact.

Review browser permission prompts carefully, use HTTPS for untrusted networks, and do not expose an unprotected LoRA Manager backend directly to the public internet.

## Support

- [LoRA Manager FAQ](./FAQ-(Frequently-Asked-Questions))
- [Troubleshooting](./Troubleshooting-Tips)
- [Extension releases](https://github.com/willmiao/lm-civitai-extension-firefox/releases)
- [中文指南](./Lora-Manager-浏览器插件)
