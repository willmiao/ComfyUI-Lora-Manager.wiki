When ComfyUI runs on a remote or headless machine, the default "Open Example Images" action tries to open a folder on the server — which does nothing useful on your local machine. The **Open Example Images Action** setting (in Settings → Example Images) lets you change this behavior.

## Three modes

| Mode | What happens | Best for |
|------|-------------|----------|
| **Open on server** (default) | Opens the folder on the server via `xdg-open` / `open` / `startfile` | ComfyUI running on the same machine as your browser |
| **Copy local path** | Copies the mapped local path to your clipboard | Remote server, no local mount — paste into Finder/Explorer manually |
| **Open custom URI** | Renders a URI template and opens it via `window.open()` | Remote server with a local mount (SMB/NFS), or deep-link automation (Shortcuts, etc.) |

## Local root

When using **Copy local path** or **Open custom URI**, you can optionally set a **Local Example Images Root**. This is the local or mounted path that mirrors the server's example images directory.

- If blank, the server-side path is reused.
- If set, the server path is translated: the relative model folder is joined under your local root.

**Typical scenario** — your server's `example_images` folder is mounted via SMB on your Mac:

- Server path: `/data/ComfyUI/example_images`
- Local mount: `/Volumes/ComfyUI/example_images`

Set the local root to `/Volumes/ComfyUI/example_images`.

## URI template placeholders

When using **Open custom URI**, you write a template using these placeholders:

| Placeholder | Expands to | Example value |
|---|---|---|
| `{{local_path}}` | Full local path | `/Volumes/ComfyUI/example_images/abc123` |
| `{{encoded_local_path}}` | URL-encoded local path | `/Volumes/ComfyUI/example_images/abc123` |
| `{{relative_path}}` | Path relative to example images root | `abc123` |
| `{{encoded_relative_path}}` | URL-encoded relative path | `abc123` |
| `{{file_uri}}` | `file://` URI | `file:///Volumes/ComfyUI/example_images/abc123` |
| `{{encoded_file_uri}}` | URL-encoded file URI | `file:///Volumes/ComfyUI/example_images/abc123` |

Use **encoded** variants when the path contains spaces or special characters and is being placed inside another URI.

## Example configurations

### macOS SMB mount — open in Finder
```
openMode:    Open custom URI
localRoot:   /Volumes/ComfyUI/example_images
uriTemplate: file://{{encoded_local_path}}
```

### Windows SMB mount — open in Explorer
```
openMode:    Open custom URI
localRoot:   Z:\ComfyUI\example_images
uriTemplate: file:///{{encoded_local_path}}
```

### Apple Shortcuts — run a custom shortcut
```
openMode:    Open custom URI
localRoot:   /Volumes/ComfyUI/example_images
uriTemplate: shortcuts://run-shortcut?name=Open%20Finder&input=text&text={{encoded_local_path}}
```

### Minimal setup — clipboard only
```
openMode:    Copy local path
localRoot:   /Volumes/ComfyUI/example_images
```
No URI template needed. Click the button, path is copied, paste it into Finder → Go → Go to Folder.
