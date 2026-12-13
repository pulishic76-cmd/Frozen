# FROZEN — Red Relic Scanner

Fan-made browser scanner for red (Mythic / rarity 6) items in Arena Breakout: Infinite.

## Upload release v1.0.2

The repository is initialized. To add the complete app, extract `FROZEN-red-relic-scanner-v1.0.2.zip` on your PC, then copy **the contents inside `FROZEN-red-only`** into this repository's root (not the enclosing folder).

The simplest method is GitHub Desktop:
1. Open GitHub Desktop and clone `pulishic76-cmd/Frozen`.
2. Extract the release ZIP.
3. Copy all files and folders from `FROZEN-red-only` into the cloned `Frozen` folder, merging with the existing README.
4. Commit to `main` and click **Push origin**.

Do not omit hidden files or folders, especially `.github/workflows/deploy-pages.yml`.

## Enable GitHub Pages

After the files are pushed:
1. Open **Settings → Pages**.
2. Set the build and deployment source to **GitHub Actions**.
3. Open **Actions → Deploy GitHub Pages** and check the build/deploy run.

The workflow verifies the red-item assets, runs the Vite production build, and deploys `dist/`.

Expected site URL: https://pulishic76-cmd.github.io/Frozen/

## Included release data

- 32 Mythic / red items
- 10 sound groups
- 20 local OGG pickup/drop samples
- 32 local item icons

Audio matching runs in the browser. This is an independent fan project and is not affiliated with Morefun Studios or Tencent.
