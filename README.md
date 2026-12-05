# WakandaBooks Desktop: releases

This repository only hosts the installers and update files for **WakandaBooks Desktop** (Windows). It contains no source code.

## Download

Latest version: [wakandabook-setup.exe](https://github.com/Titan-Deploy-SA/wakandabooks-desktop-releases/releases/latest/download/wakandabook-setup.exe)

## How it works

- Each release (tag `vX.Y.Z`) contains `wakandabook-setup.exe` and `latest.yml`.
- Installed apps read `latest.yml` from the latest release to find updates (electron-updater). The repository must therefore stay **public**.
- Releases are published only by the `wk_frontend` CI (branch `synchronization`), never by hand. Never delete a published release: apps installed at that version use it.

---

Website: [wakandabooks.com](https://wakandabooks.com)
