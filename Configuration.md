# Configuration

LoRA Manager's settings are organized by task. This page is a map to the available areas rather than a duplicate of every field's inline help.

## Settings areas

| Area | What it covers |
| --- | --- |
| **General** | Language, CivitAI API key, download backend, proxy, storage location, and related application options |
| **Interface** | Card display, model-name display, preview behavior, mature-content handling, and other visual preferences |
| **Library** | Default roots, Extra Folder Paths, Other Models, Workflow Management, Recipes Storage Path, Example Images, and Sidecar Storage |
| **Organization** | Download path and filename templates, Download Root Rules, and Priority Tags |
| **Model Paths** | Primary model roots in standalone mode; changes require a server restart |
| **AI Provider** | Optional LLM provider used by **Enrich Metadata with AI** |
| **ComfyUI Nodes** | A direct link to node-specific settings in ComfyUI; available in plugin mode |
| **About** | Version and environment details, copyable issue-report information, and documentation/support links |

Use each setting's tooltip for field-specific behavior. Specialized guides are linked below.

## ComfyUI settings versus LoRA Manager settings

Node widget appearance, autocomplete, node labels, strength steps, and related canvas behavior live in **ComfyUI Settings → LoRA Manager**.

The LoRA Manager page's Settings dialog controls the manager backend and web interface, including folders, downloads, organization, metadata, and AI providers.

## Settings and data storage

With Portable Mode off, LoRA Manager stores settings and application data in its platform-specific user configuration directory. Multiple installations can therefore share settings and cache data by default.

Portable Mode stores settings, cache data, wildcards, backups, and related files inside the LoRA Manager installation directory. It can be enabled with `LORA_MANAGER_PORTABLE=1`; use `LORA_MANAGER_PORTABLE=0` for one run to clear the persisted portable flag and return to the shared settings directory.

To give each instance a separate data directory without using Portable Mode, set `LORA_MANAGER_SETTINGS_DIR` to a different path in each launch environment. This works in plugin and standalone modes and takes precedence over Portable Mode. Standalone also accepts `--settings-path <DIR>`.

The `settings.json.example` file is intentionally minimal. Most optional settings should be changed through the UI rather than added manually.

## Reverse proxy and DNS hostname access

LoRA Manager checks the HTTP `Host` header on its API and progress WebSocket routes. When you access the manager through a reverse proxy, DNS hostname, container service name, or LAN hostname, explicitly allow each hostname with `LORA_MANAGER_ALLOWED_HOSTS`:

```bash
LORA_MANAGER_ALLOWED_HOSTS="comfy.example.com,comfy.internal"
```

Set the variable before starting ComfyUI or the standalone server, then restart the server after changing it. The allowlist applies in both modes. Entries are exact hostnames only: do not include a scheme, port, path, or wildcard. Only add hostnames whose DNS you control.

The reverse proxy must preserve the browser's original `Host` header. Otherwise, even an allowed hostname can fail the separate Origin check with `Request origin does not match Host`. For nginx, a basic proxy location is:

```nginx
location / {
    proxy_pass http://127.0.0.1:8188;
    proxy_set_header Host $http_host;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
}
```

The `Upgrade` and `Connection` headers support ComfyUI and LoRA Manager WebSockets. Direct IP and loopback access continue to work without this variable; leaving it unset preserves the default host-validation behavior.

## Specialized guides

- [Model roots and library behavior](./Model-Library)
- [Download roots, rules, and templates](./Downloading-and-Organizing-Models)
- [Workflow Library setup](./Workflow-Library)
- [Example Images](./Example-Images)
- [Remote Open for Example Images](./Remote-Open-for-Example-Images)
- [Priority Tags](./Priority-Tags-Configuration-Guide)
- [AI Provider Setup](./AI-Provider-Setup)
- [aria2 download backend](./Aria2-Download-Backend-(Experimental))
- [LoRA Syntax and Duplicate Filenames](./LoRA-Syntax-and-Duplicate-Filenames)
- [Browser Extension](./LoRA-Manager-Civitai-Extension-(Chrome-Extension))

## Multiple instances

When running more than one ComfyUI or standalone instance, use different server ports. If the instances manage different model folders, give each installation its own settings directory with Portable Mode or `LORA_MANAGER_SETTINGS_DIR`.

There is one LoRA Manager library per configured installation. Multiple model roots remain supported, but the former Active Library/multi-library selector has been removed. Existing configurations are consolidated during upgrade.

## Reporting a configuration problem

Open **Settings → About**, review the environment information, and use **Copy** to copy it as Markdown. Include the relevant details when opening a bug report. Do not post API keys, access tokens, or other secrets.
