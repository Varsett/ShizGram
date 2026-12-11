# ShizGram

[Русская версия →](README.md)

**ShizGram** is an Android app for Meta Quest 3: browse files from a Telegram
channel, organize them into categories and favorites, group multi-part archives,
download files, and view VR game cards with covers, trailers, screenshots and
descriptions.

## Download

**[Latest release →](https://github.com/Varsett/ShizGram/releases/latest)**  
File: `ShizGram.apk`

Current version: **1.1.2**.

## Installation

1. Download `ShizGram.apk` to your Quest 3 or PC.
2. Allow installing apps from unknown sources for your file manager/browser.
3. Install the APK. Via ADB:

```
adb install -r ShizGram.apk
```

Requirements: Meta Quest 3 (arm64), Android 8.0+, internet, Telegram account.

## Features

- Telegram sign-in with phone number, code, 2FA password or QR code;
- scan the latest 1,000–20,000 files of a channel or the full list;
- categories: Games, Video, Photos, Audio, Archives, Documents, Programs, Other;
- **Favorites** — a star on each card, a separate group and a
  “Download Favorites” button; the game stays in its original category;
- ascending/descending sort (arrow next to the sort dropdown);
- **Favorites** is also available in the move-to-category list;
- **Available channels** — a searchable list of the account's channels and
  groups with favorite checkboxes and quick switching; the list is cached and
  refreshed with the “Refresh” button;
- select all, show selected only, move items between categories;
- multi-part archive grouping (`*.001`, `*.zip.001`, `*.partN.rar`, `*_partN.rar`, `*.z01`, `*.r00`);
- download all parts of an archive or only the selected ones;
- progress, pause, cancel and resume;
- game cards: cover, trailer, screenshots, translated description and API info;
- manual game-to-package binding when automatic detection fails;
- settings export/import to ZIP with selectable sections: UI settings, game
  bindings, favorites, catalog database, game catalog cache and Telegram account;
- automatic updates via GitHub Releases;
- **help** via the “?” button: quick start, categories, downloading, games, API and security;
- **English interface** with an EN/RU language switch in the header.

## Telegram API keys

Built-in keys are used by default. You can set your own in
**Settings → API Telegram** (get them at my.telegram.org → API development tools).

`api_id` and `api_hash` are stored separately from other settings and are not
included in exports. Changing the keys resets the Telegram session, so you will
need to sign in again.

## Security

- the TDLib session is stored in the app's internal storage;
- if your headset is lost, terminate the ShizGram session in any Telegram client:
  **Settings → Privacy and Security → Active Sessions**;
- the settings screen has a “Log out” button that deletes the session files
  from the device;
- the app contains no analytics and does not send data to third parties;
  network access is used only for Telegram and the game catalog API.

## Updates

The app checks the latest GitHub release (at most once every 6 hours). If a new
version is available, it offers to download and install the APK. You can also
check manually in **Settings → App update**.

If automatic installation is unavailable, download the APK from the releases
page and install it over the old version — your data and session are preserved.

## Notes

- Game screenshots come from signed API URLs; some links expire over time.
  If there are no live links, the screenshots button becomes inactive.
- Internet is required to view covers and trailers.
- The app is distributed free of charge, “as is”.

Questions and bug reports: [Issues](https://github.com/Varsett/ShizGram/issues).
