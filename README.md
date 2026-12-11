# Thumbnails for Cmdr 0.61.0

This patch adds a **Thumbnails** toggle to the Cmdr file pane. In this mode, the pane displays a grid with image thumbnails and standard icons for other file types. The grid is available for local files in full list mode.

The patch targets the Cmdr 0.61.0 source code (`61612c0`). To use it, you need to build Cmdr separately from source. [Cmdr 0.61.0 release](https://github.com/getcmdr/cmdr/releases/tag/v0.61.0)

- [Apparoo Labs — projects by the patch author](https://apparoolabs.pages.dev/uk/)
- [Cmdr — official file manager website](https://getcmdr.com/)

```sh
git clone --branch v0.61.0 https://github.com/getcmdr/cmdr.git
cd cmdr
git apply --check /absolute/path/to/cmdr-v0.61.0-thumbnails.patch
git apply /absolute/path/to/cmdr-v0.61.0-thumbnails.patch
pnpm install
pnpm build
```

The project documentation lists the system dependencies needed to build Cmdr. The patch was verified against a clean checkout of version 0.61.0. Other versions require separate verification. [Cmdr contributor documentation](https://github.com/getcmdr/cmdr/blob/v0.61.0/CONTRIBUTING.md)

The Cmdr 0.61.0 source code is distributed under the Business Source License 1.1. A copy of the license is included in this repository. [LICENSE](LICENSE)
