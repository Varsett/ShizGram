# ShizGram

[Русская версия →](README.md)

Telegram channel file catalog for Meta Quest 3.

**Download:** [latest release](https://github.com/Varsett/ShizGram/releases/latest) · `ShizGram.apk`  
**Version:** 1.1.5

## Features

- Telegram sign-in with phone number, code, 2FA password or QR code.
- Scan the latest N channel files or the full list.
- Available channels and groups: search, favorite channels, switching, cache and manual refresh.
- Favorites: games from different channels; download favorites without switching the current channel.
- Categories: Games, Video, Photos, Audio, Archives, Documents, Programs, Other.
- Move files between categories and add them to Favorites.
- Sort by size, name, part count, date and duplicates; ascending or descending.
- File publication date on each card.
- Selection: select all and show selected only.
- Multi-part archive grouping: `.001`, `.zip.001`, `.partN.rar`, `_partN.rar`, `.z01`, `.r00`.
- Download all archive parts or only selected ones; two parallel downloads, progress, pause, cancel, resume.
- Game cards: cover, trailer, screenshots, translated description, API information.
- Manual game-to-package binding and automatic binding via the catalog; FFA is used only for games not identified by name and falls back silently when unavailable.
- Manual binding shows the full FFA list; game names and packages are highlighted in different colors.
- Colored card info: size, part count, publication date, category and `#channel`.
- Game information shows the FFA release date and the Telegram publication date.
- The channel name in the header preserves its original case.
- Screenshots button is disabled when API links have expired.
- Help via the “?” button with a table of contents and descriptions of every button, list and setting.
- Color-coded file/archive statistics in the header.
- The Meta button is enabled only for a real API URL; games outside Meta do not get a fabricated link.
- Russian and English interface; the language is switched in Settings.
- Settings for row density, separate media window, “Link” visibility, scan limit and the number of parallel downloads.
- Message cache and downloaded file cache sizes; cache clear buttons (downloaded archives in `ShizGram` are not deleted).
- Custom `api_id` and `api_hash`; changing keys resets the session.
- Export and import settings by section: interface, bindings, favorites, database, cache, account (session and API keys).
- Import applies only the data present in the archive; a separate warning for the account section.
- Automatic updates via GitHub Releases without signing in.
- Update check and manual download buttons without an exposed GitHub link.
- Security: TDLib session in internal storage, sign-out, active-sessions note.
- Downloads are saved to `Android/data/com.quas.tgdownloader/files/ShizGram/`.

## Installation

- Meta Quest 3 (arm64), Android 8.0+, Telegram, internet.
- Download `ShizGram.apk` from the latest release and install it.
- Via ADB: `adb install -r ShizGram.apk`.
