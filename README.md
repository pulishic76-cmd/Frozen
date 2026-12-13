# FROZEN — Red Relic Scanner

Fan-made browser scanner for red (Mythic / rarity 6) items in Arena Breakout: Infinite.

## Release contents

The complete FROZEN v1.0.2 source package is stored in `.github/FROZEN-release.tar.xz`. The GitHub Actions workflow extracts it, verifies the included data and assets, runs the Vite production build, and deploys the resulting `dist/` directory.

Included:
- 32 Mythic / red items
- 10 sound groups
- 20 local OGG pickup/drop samples
- 32 local item icons

## One-time GitHub Pages setup

1. Open this repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **GitHub Actions** as the source.
3. Open **Actions** and rerun the latest **Deploy FROZEN to GitHub Pages** workflow if it does not start automatically.

The workflow already builds the app and publishes the artifact. GitHub Pages must be enabled once in repository settings; the connected GitHub integration cannot enable this repository setting on the owner's behalf.

Expected site URL: https://pulishic76-cmd.github.io/Frozen/

## Technical notes

- Vite base path is configured for the GitHub Pages project URL.
- The deployment verifies all 20 OGG files and 32 PNG icons before publishing.
- Audio matching runs in the browser.

This is an independent fan project and is not affiliated with Morefun Studios or Tencent.
