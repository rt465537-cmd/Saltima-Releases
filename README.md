# Saltima releases

![macOS 27+](https://img.shields.io/badge/macOS-27%2B-1c1c1e?style=flat-square&logo=apple&logoColor=white)
![Apple Silicon](https://img.shields.io/badge/Apple%20Silicon-arm64-1c1c1e?style=flat-square&logo=apple&logoColor=white)
![Tauri](https://img.shields.io/badge/Tauri-app-24C8DB?style=flat-square&logo=tauri&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-core-000000?style=flat-square&logo=rust&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-UI-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Latest release](https://img.shields.io/github/v/release/rt465537-cmd/Saltima-Releases?style=flat-square&label=latest)

This public repository hosts Saltima app releases only. It contains no source code and no secrets.

## Download and install (manual)

1. Download the newest `Saltima_<version>-unsigned.zip` from the [latest release](https://github.com/rt465537-cmd/Saltima-Releases/releases/latest).
2. Unzip it.
3. Move `Saltima.app` into your Applications folder, replacing an older copy when asked.
4. Open Saltima. macOS may ask for approval because Saltima has no paid Apple certificate.

### If macOS asks for approval (Open Anyway)

1. Open **System Settings > Privacy & Security**.
2. Find Saltima in the Security section and click **Open Anyway**.
3. Enter your Mac password if asked, then open Saltima again.

You only need this approval once per new version. Saltima is not notarized by Apple.

## Updates inside Saltima

Open **Settings > Updates** to check manually, or turn on **Check for updates when Saltima starts**. When an update is offered:

1. Click **Download update**. Nothing downloads until you click.
2. Wait until the update is ready.
3. Click **Restart & Install** and confirm. Nothing installs until you confirm the restart dialog.
4. After restarting, approve Saltima once in **System Settings > Privacy & Security > Open Anyway** if macOS asks.

Saltima 1.0.1 has no updater. The first updatable release must be installed once manually from this page.

## Files in each release

- `latest.json` - version information used by Saltima's built-in updater.
- `Saltima_<version>_aarch64.app.tar.gz` - updater package for Apple Silicon Macs.
- `Saltima_<version>_aarch64.app.tar.gz.sig` - signature for the updater package.
- `Saltima_<version>-unsigned.zip` - manual install archive (contains `Saltima.app` and `README.txt`).
- `SHA256SUMS.txt` - SHA-256 checksums of the updater package and manual zip.

The updater signature is separate from Apple signing. Saltima verifies the package signature and signed version before installing. Do not publish an asset without its signature, and never replace assets of an already published release: fix forward with a higher version instead.
