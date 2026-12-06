# Troubleshooting

## Start with the basic checks

1. Update LoRA Manager to the latest stable release, or deliberately switch to its nightly channel when testing an unreleased fix.
2. Restart the server when an update or model-path change requires it.
3. Hard-refresh the browser with **Ctrl+Shift+R** or **Cmd+Shift+R** so cached frontend files do not mix versions.
4. Prefer a stable ComfyUI release when diagnosing compatibility problems. LoRA Manager's nightly channel and ComfyUI nightly builds are separate things.

## Files added outside LoRA Manager do not appear

Use **Refresh** on the affected page. To narrow the work, refresh only the affected model root or use the folder's refresh action.

Restarting the server only restores cached data; it does not replace Refresh. Use **Rebuild Cache** only if Refresh does not resolve a suspected cache inconsistency.

## Models disappear when a drive is disconnected

An offline root is not treated as an empty library. Reconnect the drive and refresh its root. Avoid rebuilding caches or deleting entries while the storage location is unavailable.

## Downloads fail

- Confirm that the model URL and selected model type are supported.
- Check the CivitAI API key and whether the version has early-access or paid restrictions.
- For gated or private Hugging Face repositories, configure a Hugging Face access token.
- Review the download item's error and the backend log before retrying.
- If CivitAI is rate-limiting requests, wait for the cooldown. The browser extension can automatically pause and resume compatible queues.

## Previews or metadata look stale

Use Refresh first for file changes. If a single model's remote metadata is wrong, use its metadata refresh action. If a whole category remains inconsistent, rebuild that category's cache.

For preview files stored in centralized sidecar storage, verify the configured storage path before moving or deleting files manually.

## LoRA Manager API returns 403 through a reverse proxy

If the page loads but `/api/lm/*` requests return `Forbidden Host header`, add the external hostname to `LORA_MANAGER_ALLOWED_HOSTS` and restart the server. This also applies to direct DNS, LAN, and container hostnames without a reverse proxy.

If the error is `Request origin does not match Host`, configure the proxy to preserve the original `Host` header. For nginx, use `proxy_set_header Host $http_host;` and ensure WebSocket upgrade headers are forwarded.

See [Reverse proxy and DNS hostname access](./Configuration#reverse-proxy-and-dns-hostname-access) for the configuration rules and a complete nginx example.

## Collect information for an issue

1. Open **Settings → About** and click **Copy** to copy the LoRA Manager, ComfyUI, frontend, Python, OS, and browser versions.
2. Capture the exact error, reproduction steps, relevant ComfyUI or standalone backend log entries, and browser-console errors.
3. Redact API keys, access tokens, cookies, and other secrets.
4. Search [existing issues](https://github.com/willmiao/ComfyUI-Lora-Manager/issues) before opening a new one.
5. Use the [bug report template](https://github.com/willmiao/ComfyUI-Lora-Manager/issues/new?template=bug_report.md).

For usage questions, also check the [FAQ](./FAQ-(Frequently-Asked-Questions)) and the relevant guide in the sidebar.
