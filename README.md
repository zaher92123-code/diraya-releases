# Diraya — desktop downloads

This repo holds the published installers and the auto-update manifest for
the Diraya desktop app. The application **source code is private**; only
the built binaries live here so they can be downloaded without a login.

## Download

- **macOS** (Apple Silicon): [Diraya.dmg](https://github.com/zaher92123-code/diraya-releases/releases/latest/download/Diraya.dmg)
- **Windows**: [Diraya-setup.exe](https://github.com/zaher92123-code/diraya-releases/releases/latest/download/Diraya-setup.exe)

On first launch:
- **macOS**: right-click the app → **Open** (the build is unsigned for now).
- **Windows**: click **More info → Run anyway** past SmartScreen.

Both prompts disappear once code-signing certificates are added.

## Auto-updates

Installed apps check `latest.json` on the latest release and update
themselves in the background. No manual re-download needed after the
first install.
