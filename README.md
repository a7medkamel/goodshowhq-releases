# GoodShowHQ — Releases

Downloads for the **GoodShowHQ desktop app** (macOS, Windows, Linux).

👉 **[Get the latest version](https://goodshowhq.com/#/downloads)**

This repository holds only built installers and the update manifests
the app's auto-updater reads. There is no source code here.

## What's in a release

| File | Platform |
| --- | --- |
| `goodshowhq-desktop-<version>-arm64.dmg` | macOS (Apple Silicon) |
| `goodshowhq-desktop-<version>-x64.dmg` | macOS (Intel) |
| `goodshowhq-desktop-<version>-setup.exe` | Windows 10 / 11 |
| `goodshowhq-desktop-<version>.AppImage` | Linux (any distro) |
| `goodshowhq-desktop_<version>_amd64.deb` | Debian / Ubuntu / Raspberry Pi OS |
| `latest*.yml`, `*.zip`, `*.blockmap` | Used by the in-app auto-updater |

## First launch

The app isn't code-signed yet:

- **macOS** — right-click the app → **Open** → **Open**.
- **Windows** — **More info** → **Run anyway**.

You only need to do this once.

## Running on Home Assistant instead

If you have a Home Assistant box, the add-on is the better option — it
runs around the clock without leaving a computer on:
**[goodshowhq-ha-addons](https://github.com/a7medkamel/goodshowhq-ha-addons)**

---

Not affiliated with YouTube, Google LLC, Apple, Microsoft, or the Home
Assistant project.
