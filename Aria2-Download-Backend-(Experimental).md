# aria2 Download Backend (Experimental)

## Overview

LoRA Manager now supports choosing the backend used for model downloads.

The default option is still **Python (built-in)**. In addition, LoRA Manager now includes experimental support for **aria2 (experimental)**.

This option is intended for users who want a more specialized download tool for large model transfers.

---

## Why This Feature Exists

The built-in Python downloader works well and remains the default, but it runs inside the same backend process that also serves LoRA Manager and ComfyUI-related requests.

The experimental **aria2** backend was added to help with situations where users want:

- Better download speed
- Better bandwidth utilization
- Downloads handled by a dedicated external tool
- Less risk of heavy downloads contributing to ComfyUI lag or stuck generations
- Better overall stability during large or repeated downloads

---

## What Is aria2?

[`aria2`](https://aria2.github.io/) is a lightweight command-line download utility designed for efficient file transfers.

It supports segmented downloading and multiple connections, which can help improve throughput when downloading large files. It is widely used and well suited for handling model downloads outside the main Python backend process.

---

## Performance

In testing, using aria2 as the download backend resulted in download speeds **at least 3x faster** compared to the built-in Python downloader.

---

## Install aria2

### Windows

You can install aria2 by downloading the Windows build from the official project:

- Project site: [aria2](https://aria2.github.io/)
- Releases: [aria2 releases](https://github.com/aria2/aria2/releases)

After extracting it, make sure you can access `aria2c.exe`.

You can either:

- Add the folder containing `aria2c.exe` to your system `PATH`
- Or leave it where it is and later set the full executable path inside LoRA Manager

Example executable path:

`C:\tools\aria2\aria2c.exe`

### Linux

Install aria2 with your package manager. Examples:

```bash
sudo apt install aria2
```

```bash
sudo dnf install aria2
```

```bash
sudo pacman -S aria2
```

In most cases, package-manager installation makes `aria2c` available in your system `PATH` automatically.

Example executable path:

`/usr/bin/aria2c`

### macOS

Install aria2 with Homebrew:

```bash
brew install aria2
```

In most cases, Homebrew installation makes `aria2c` available in your system `PATH` automatically.

Example executable path:

`/opt/homebrew/bin/aria2c`

On Intel Macs, it may also be:

`/usr/local/bin/aria2c`

---

## Enable aria2 in LoRA Manager

1. Open **Settings** in LoRA Manager.
2. Go to the **Downloads** section.
3. Find **Download backend**.
4. Change it from **Python (built-in)** to **aria2 (experimental)**.

That is enough if `aria2c` is already available from your system `PATH`.

---

## Optional: Configure aria2c Path

LoRA Manager looks for `aria2c` in this order:

1. The path set in **aria2c path**
2. Your system `PATH`

If `aria2c` is already in `PATH`, you can leave **aria2c path** empty.

If it is not in `PATH`, set **aria2c path** to the full path of the executable.

Examples:

- Windows: `C:\tools\aria2\aria2c.exe`
- Linux: `/usr/bin/aria2c`
- macOS: `/opt/homebrew/bin/aria2c`

---

## Notes and Limitations

- **aria2** support is currently experimental.
- **Python (built-in)** remains the default download backend.
- You do not need to start a separate aria2 daemon manually. LoRA Manager handles that internally when needed.
- If aria2 cannot be found or fails to start, install aria2 first or set **aria2c path** correctly and try again.

If you want to switch back at any time, change **Download backend** back to **Python (built-in)** in Settings.
