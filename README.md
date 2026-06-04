# Bridge — downloads & updates

Public distribution for **Bridge**, the Mac ↔ Android continuity app. This repo
holds **release binaries and the update manifest only — no source code.**

- **Download:** see the latest [Release](https://github.com/SuyashBajpai06/bridge/releases/latest) for the Mac `.dmg` and Android `.apk`.
- **`manifest.json`** is what the apps check for in-app updates.

## Releasing a new version
1. Upload the new `Bridge-<ver>-Release.dmg` + `Bridge-<ver>-Release.apk` to a new GitHub Release (tag `v<ver>`).
2. Bump `version` / `versionCode` + the asset `url`s in `manifest.json`.
Clients pick it up on next launch.
