# Cartoon Read

<p align="center">
  <img src="assets/cartoon-read-mascot.svg" alt="Original Cartoon Read mascot" width="132" />
</p>

**A free Android manga and comic reader by GrowkillHD.**

Cartoon Read is an independently maintained Android reading app built on the [Mihon](https://github.com/mihonapp/mihon) project. It keeps Mihon's extension-based approach to discovering and reading manga while adding Cartoon Read branding, visual customization, and its own release/update experience.

> Cartoon Read is not affiliated with or endorsed by the Mihon team. The app does not bundle comics or guarantee the availability of any third-party source.

## Real app screenshots

These screenshots were captured directly from the **Cartoon Read v1.1.0 Android 14 emulator test**. They show the running application, not generated mockups. The series details and reader examples use the **Asura Scans extension** installed through the preconfigured Keiyoushi extension store.

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/02-series-asura-scans.png" width="210" alt="Real Cartoon Read series details showing Solo Max-Level Newbie from Asura Scans" /></td>
    <td align="center"><img src="docs/screenshots/03-reader-asura-scans.png" width="210" alt="Real Cartoon Read chapter reader displaying a chapter from Asura Scans" /></td>
    <td align="center"><img src="docs/screenshots/01-extension-stores-keiyoushi.png" width="210" alt="Real Cartoon Read extension stores page with Keiyoushi configured" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Series details · Asura Scans</sub></td>
    <td align="center"><sub>Chapter reader · Asura Scans</sub></td>
    <td align="center"><sub>Preconfigured Keiyoushi store</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/04-favorite-cover-border.png" width="210" alt="Real Cartoon Read series details showing the gold favorite cover border" /></td>
    <td align="center"><img src="docs/screenshots/05-more.png" width="210" alt="Real Cartoon Read More screen with the original Cartoon Read mascot and app options" /></td>
    <td align="center"><img src="docs/screenshots/06-about-v1.1.0.png" width="210" alt="Real Cartoon Read About screen showing version 1.1.0 and creator attribution" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Favorite cover border</sub></td>
    <td align="center"><sub>More and app navigation</sub></td>
    <td align="center"><sub>About · v1.1.0</sub></td>
  </tr>
</table>

<sub>Captured on an Android 14 (API 34) emulator from the private repository's successful v1.1.0 device-test run. Third-party series artwork and chapter pages are supplied by their extension/source providers; Cartoon Read does not bundle or host that comic content. The app's appearance can vary with the selected theme and device settings.</sub>

## Download

Download the latest APK from this repository's **[Releases](https://github.com/GrowkillHD/Cartoon-Read-Releases/releases)** section. **Latest official release: v1.2.0 — December 31, 2026.**

**Current app version:** 1.2.0

When a public release is available, choose the APK that matches your device:

| APK | Intended devices |
| --- | --- |
| `CartoonRead-1.2.0-arm64-v8a.apk` | Most modern Android phones and tablets (64-bit ARM) |
| `CartoonRead-1.2.0-armeabi-v7a.apk` | Older 32-bit ARM devices |
| `Cartoon-Read-Official-v1.2.0.apk` | Universal APK for broad device compatibility; larger download |

If you are unsure, most modern Android devices should use **arm64-v8a**. The universal APK is the easiest single-file option but is larger. Do not install multiple variants over one another.

**Updating from Cartoon Read 1.1.0:** install the v1.2.0 APK over your existing app. The official package ID and production signing key are preserved, so Android can update the app in place without uninstalling it or clearing your data.

## Features

### Reading and library
- Read manga and comics from supported sources through extensions.
- Keep a personal library of series and track reading progress.
- Browse series details and chapter lists supplied by each source.
- Download chapters for offline reading.
- Customize the reading experience, including reading direction and reader layout.
- Supports reader layouts such as long strip and page-based reading, depending on the selected reader settings and content.

### Sources and extensions
- Uses an extension-based source system rather than bundling third-party comic catalogs.
- The Keiyoushi extension repository is preconfigured, so users can browse and install compatible extensions from the app.
- Source availability, catalog metadata, and chapter access depend on the extension and its provider.
- Cartoon Read does not host or provide comic content.

### Personalization
- Cartoon Read's own visual identity, including its Cartoon Pop color styling, customized typography, rounded interface elements, and cover presentation.
- A comfortable grid layout is the default library presentation.
- Appearance and reader settings can be adjusted in the app.

### Updates
- Check for updates from **About**.
- The app also checks for a newer version while it is open.
- Release notes are published with each version in this repository.

### Move from Mihon
Cartoon Read supports restoring a compatible Mihon backup:
1. Create a backup in Mihon from **Settings → Data and storage**.
2. Open Cartoon Read and restore the backup.
3. Sign in to any tracking services again if needed.

Cartoon Read can be installed alongside Mihon. Tracker sessions may need to be authorized again.

## Requirements

- Android 8.0 (API 26) or newer.
- An internet connection to browse online sources, install extensions, and read online chapters.
- Compatible extensions for the sources you want to use.

## Installation

1. Open [Releases](https://github.com/GrowkillHD/Cartoon-Read-Releases/releases).
2. Download the APK variant for your device.
3. Open the downloaded APK.
4. If Android asks, allow your browser or file manager to install unknown apps.
5. Continue with Android's installation prompts.

Only install APKs published by the official **GrowkillHD/Cartoon-Read-Releases** repository.

## Version history

See [CHANGELOG.md](CHANGELOG.md) for Cartoon Read-specific changes. The full release notes and APK files are attached to each GitHub release.

## Project repositories

- **Public downloads and release notes:** [Cartoon-Read-Releases](https://github.com/GrowkillHD/Cartoon-Read-Releases)
- **Private development source:** The source repository is maintained separately and is not distributed through this public download repository.

## Credits, licensing, and notices

Cartoon Read is based on [Mihon](https://github.com/mihonapp/mihon). The project is licensed under the Apache License 2.0; see the upstream-derived project's [LICENSE](https://github.com/GrowkillHD/Cartoon-Read/blob/main/LICENSE) and [NOTICE](https://github.com/GrowkillHD/Cartoon-Read/blob/main/NOTICE) files for license and attribution information. The Comic Relief font is distributed under the SIL Open Font License 1.1.

Please respect the terms of each extension and content provider. Users are responsible for ensuring that their use of sources and content complies with applicable laws and provider terms.

---

**Made by GrowkillHD.**
