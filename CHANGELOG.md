# Cartoon Read — Changelog

This file tracks changes specific to Cartoon Read. Each published version should also include its release notes in the GitHub Releases entry.

## [1.2.0] - 2026-12-31

### Major update
- Added a branded Cartoon Read startup screen.
- Added All and Uncategorized library views and category labels beside series titles.
- Added Midnight Aurora and Sakura Bloom themes.
- Added optional interface tap sounds with three distinct variants.
- Improved extension compatibility and reliability, including fixes in extension loading and chapter/download handling.
- Fixed the startup task transition that could leave the app closed on a first launch or after clearing app data.
- Updated library and reader interactions and improved category handling.

### New-install default settings
- Library metadata refresh: **On**.
- Mark duplicate chapters as read: **After reading a chapter**.
- Automatic library updates: **Every time the app opens**.
- Automatic update restrictions: **Wi-Fi only** and **unmetered network**.
- Split wide pages: **Off** in paged and long-strip modes.
- Disable zoom out: **On**.
- Downloads only on Wi-Fi: **Off**.
- High quality renderer: **On**.
- Highest extension content rating: **Everyone**.

### Upgrade compatibility
- The production application ID remains `app.cartoonread`.
- The production signing key is unchanged.
- Existing official v1.1.0 users can install v1.2.0 directly without uninstalling or losing app data.
- Existing user preferences are preserved; the listed defaults apply to preferences that have not previously been customized.

## [1.1.0] - 2026-12-29

### Added
- Preconfigured Keiyoushi extension repository, making compatible sources available to install from Browse.
- GrowkillHD creator attribution in the app and About screen.
- Manual update check in About, plus automatic update checks while the app is open.
- Series rating and reader count when provided by the source, with a fallback when the source has no record.
- Add to favorites action with an optional gold cover border, configurable in Appearance settings.

### Changed
- Updated app icons and icons throughout the interface, including the animated bottom navigation bar and app shortcuts.
- New reader defaults: long strip layout, duplicate chapter skipping, wide-page splitting, load-ahead on any network, and tap zones disabled. Existing reader preferences are preserved.

### Fixed
- Prevented the updater from offering an older release as an available update.

## [1.0.0] - 2026-12-27

- First published Cartoon Read release.
- Introduced the Cartoon Read Android application and its initial branded experience.

---

Feature availability can depend on the installed extension, source website, Android version, and device.
