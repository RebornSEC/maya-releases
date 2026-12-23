<p align="center">
  <img src="assets/splash.png" alt="Maya - local-first knowledge workspace" width="100%" />
</p>

<p align="center">
  <strong>A local-first knowledge workspace for Windows, macOS and Linux.</strong><br />
  Your notes are plain Markdown files in a folder you control - no lock-in, no cloud, no telemetry.
</p>

<p align="center">
  <a href="https://github.com/RebornSEC/maya-releases/releases/latest"><img src="https://img.shields.io/badge/Download-Latest%20Release-7c5cff?style=for-the-badge" alt="Download" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-2b2b3a?style=flat-square" alt="Platforms" />
</p>

---

## Download

This repository hosts the official Maya downloads and the update feed the app reads.
The application source code is not published here.

Download the latest version from the [releases page](https://github.com/RebornSEC/maya-releases/releases).

### Windows

| File | Description |
| --- | --- |
| `Maya-Setup-<version>.exe` | Installer with Start Menu and desktop shortcuts |
| `Maya-<version>-portable.exe` | Single-file portable build - no installation required |

The installer is per-user (no administrator rights needed), supports a custom install location, and preserves your vaults and settings on upgrade and uninstall.

> **Note:** builds are currently unsigned, so Windows SmartScreen may show *"Windows protected your PC"* on first run. Choose **More info > Run anyway**.

### macOS

DMG available on the [releases page](https://github.com/RebornSEC/maya-releases/releases).

### Linux

AppImage and `.deb` packages available on the [releases page](https://github.com/RebornSEC/maya-releases/releases).

---

## Verifying a download

Every release includes `SHA256SUMS.txt` with the SHA-256 hash of each file. Maya uses it to verify every update before installing, so keep it alongside the downloads.

On Windows:

```powershell
Get-FileHash .\Maya-Setup-<version>.exe -Algorithm SHA256
```

On macOS or Linux:

```bash
sha256sum Maya-Setup-<version>.exe
```

---

## Updates and notifications

Maya checks this repository's release feed for new versions and shows an in-app notification when one is available. Updates are downloaded in the background, verified against the published checksum, and installed with one click.

No account, no token and no configuration are required.

---

## System requirements

| | Minimum |
| --- | --- |
| **OS** | Windows 10+, macOS 11+, Ubuntu 20.04+ / Debian 11+ |
| **RAM** | 4 GB |
| **Disk** | 200 MB for the app, plus your vault |

---

## Feedback and support

- **Report a bug or request a feature** in the [issue tracker](https://github.com/RebornSEC/maya-releases/issues)

---

## License

Maya is proprietary software. All rights reserved.
