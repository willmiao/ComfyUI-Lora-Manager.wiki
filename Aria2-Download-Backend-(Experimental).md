# aria2 Download Backend

LoRA Manager can use either its built-in Python downloader or the external **aria2** download tool. Python remains the default; aria2 is available for users who want downloads handled by a dedicated process.

## Why use aria2?

Depending on the connection and server, aria2 can provide:

- Better bandwidth utilization through segmented downloads.
- Download work isolated from the main LoRA Manager Python process.
- A dedicated tool for large or repeated model transfers.

Actual speed depends on the source server, network, rate limits, and file size. aria2 does not bypass CivitAI access restrictions or rate limits.

## Install aria2

### Windows

Download a Windows build from the [aria2 releases page](https://github.com/aria2/aria2/releases), extract it, and locate `aria2c.exe`.

Either add its directory to your `PATH`, or configure the full executable path in LoRA Manager.

### Linux

Install aria2 with your package manager, for example:

```bash
sudo apt install aria2
```

```bash
sudo dnf install aria2
```

```bash
sudo pacman -S aria2
```

Package-manager installations normally place `aria2c` on your `PATH`.

### macOS

With Homebrew:

```bash
brew install aria2
```

## Enable aria2

1. Open **LoRA Manager Settings → General**.
2. Find **Download backend**.
3. Change **Python (built-in)** to **aria2**.

If `aria2c` is available on your `PATH`, no further path configuration is required.

## Configure the executable path

If aria2 is not on `PATH`, set **aria2c path** to the executable, for example:

- Windows: `C:\tools\aria2\aria2c.exe`
- Linux: `/usr/bin/aria2c`
- macOS: `/opt/homebrew/bin/aria2c` or `/usr/local/bin/aria2c`

LoRA Manager checks the configured path first, then searches `PATH`.

## Notes

- You do not need to start an aria2 daemon manually; LoRA Manager starts the process when needed.
- If aria2 cannot be found or fails to start, check the installation and executable path.
- Switch back to **Python (built-in)** at any time through the same setting.
- Download roots, path templates, and filename templates apply regardless of backend. See [Downloading and Organizing Models](./Downloading-and-Organizing-Models).
