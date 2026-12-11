# Cmdr Thumbnails — image previews for the macOS file manager

Cmdr Thumbnails adds an **image thumbnail grid** to [Cmdr](https://getcmdr.com/), the two-pane file manager for macOS. Use the **Thumbnails** toggle to spot photos and other images at a glance. The grid shows previews for images and standard file icons for other files.

This patch is a project from **Apparoo Labs**, an independent studio building apps and utilities for Mac. [Browse the Apparoo Labs app catalog](https://apparoolabs.pages.dev/#products) for tools for typing, TV streaming, and download management.

## Compatibility

- Verified against a clean checkout of [Cmdr 0.61.0](https://github.com/getcmdr/cmdr/releases/tag/v0.61.0), commit `61612c0`.
- Available for local files in full list mode.
- Requires a separate build from source. Compatibility with other Cmdr versions has not been verified.

## Apply the patch and build Cmdr

Install the build prerequisites from the [Cmdr contributor documentation](https://github.com/getcmdr/cmdr/blob/v0.61.0/CONTRIBUTING.md). Then run these commands from a directory where you want to keep the two checkouts. The `git apply --check` step tests whether the patch can be applied before changing the source files.

```sh
git clone --branch v0.61.0 https://github.com/getcmdr/cmdr.git
git clone https://github.com/McKanz1e/cmdr-thumbnails.git
cd cmdr
git apply --check ../cmdr-thumbnails/cmdr-v0.61.0-thumbnails.patch
git apply ../cmdr-thumbnails/cmdr-v0.61.0-thumbnails.patch
pnpm install
pnpm build
```

You can also [view or download the patch file](cmdr-v0.61.0-thumbnails.patch) separately.

## Project links

- [Cmdr — official website and downloads](https://getcmdr.com/)

## License

The Cmdr 0.61.0 source code is distributed under the Business Source License 1.1. See the [license included in this repository](LICENSE).
