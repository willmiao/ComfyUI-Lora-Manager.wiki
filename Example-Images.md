# Example Images

Example images are local copies of model examples. They are separate from a model card's selected preview image, although downloaded examples can be used when cycling card previews.

## Set the storage folder

Open **Settings → Library → Example Images** and set **Download Location**. This folder is used for downloaded and custom example images.

Enable **Auto Download Example Images** only if you want examples fetched automatically for models that do not have local examples. Leaving it off lets you download examples only when requested.

## Download examples

Example images can be downloaded from model actions and from library-wide example-image actions. Bulk downloads provide progress and can be paused, resumed, or stopped from the download interface.

Transient failures and incomplete folders can be retried. A partially downloaded example folder is not treated as complete.

## Add custom examples

Open a model's example gallery to add local images or videos. Custom examples use the same configured storage location as downloaded examples.

You can replace the model's selected preview separately without changing the example collection.

## Card preview cycling

When **Settings → Interface → Card Preview → Example Image Cycling** is enabled, hovering over the preview area cycles through available examples.

The interval can be set to Fast, Normal, or Relaxed. Cycling does not change the model's selected preview, and video previews are not affected.

## Open the example folder remotely

**Open Example Images** can behave in three ways:

- Open the folder on the server.
- Copy a mapped local path.
- Open a custom URI for a mount or deep-link workflow.

The server, local path mapping, and URI placeholders are described in [Remote Open for Example Images](./Remote-Open-for-Example-Images).

## Cleanup and storage

Library-wide example-image tools can clean up empty or obsolete example folders. Review the target storage path before running cleanup or deleting examples.

Example images have their own storage setting; they are not the same as `.metadata.json` sidecars or the selected preview files managed by [Sidecar Storage](./Model-Library).

## Troubleshooting

- If adding a custom example asks for setup, configure **Download Location** first.
- If the Open action appears to do nothing on a remote server, use **Copy local path** or configure **Open custom URI**.
- If a download was interrupted, retry the missing examples rather than assuming the partial folder is complete.
- See [Troubleshooting](./Troubleshooting-Tips) and the [FAQ](./FAQ-(Frequently-Asked-Questions)) for general diagnosis.
