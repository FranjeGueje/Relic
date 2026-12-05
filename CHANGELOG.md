# Changelog

The history of the previous Relic (the desktop launcher, versions up to 0.6.x) is in the `legacy` branch.

## 1.3.0 — Game search and rakun 0.5.0

### Added

- rakun 0.5.0 (the interface and the rakun inside the AppImage): live search bar to filter the game library, opened from the header button, `/` on keyboard, or `L2` on a controller.

## 1.2.2 — rakun 0.4.3

### Fixed

- rakun 0.4.3 (the rakun inside the AppImage): a GOG install or update no longer hangs forever when gogdl fails to write a file (it is stopped after a minute and the download ends in error), an install, update or repair whose helper failed on a file ends in error instead of done, and canceling a download stops the helper with all its processes.

## 1.2.1 — GOG login

### Fixed

- GOG's login no longer gets stuck on Cloudflare's check (error 600010): its window now keeps Chromium's own user agent instead of a made-up Chrome that the check always rejected.

### Changed

- Removed the user agent code that itch.io's login never reached (it does not use the login window).

## 1.2.0 — itch.io and rakun 0.4.0

### Added

- itch.io: its games show up in the library and install like the others. Relic asks how to log in: A) authorize rakun in your own browser (itch.io's protection does not accept Relic's window), or B) paste an API key in a small window of Relic.

### Changed

- rakun 0.4.0 (the interface and the rakun inside the AppImage): a game whose download fails is no longer shown as installed (for example GOG without disk space), sessions are not lost without a network, and rakun warns if a store's tool changes what it prints.
- Zoom's Windows games can be added to Steam (the first Play runs the installer) or installed now.
- The SteamGridDB key is never read back: rakun only says whether there is one, and the menu shows «configured» or «not configured» (Relic lets the `steamgriddb.hasApiKey` call through).
- Relic's own package script downloads rakun from the tag the submodule points at, so it can ship a rakun pre-release.

### Fixed

- The previous Relic's `~/.local/share/relic` is only removed when it is the link the migration left: a real folder (the previous Relic was not migrated because rakun already had its folder) was deleted with everything in it.
- The stores' login pages no longer get camera, microphone, location, notifications or any other permission (Electron granted them all). Only Relic's own screens may read the clipboard.
- `install.sh` put Relic's artwork on the last shortcut of Steam's list, which was another game when Relic was not the last one; it now finds Relic's own shortcut.

## 1.1.1 — Rakun 0.3.1

### Changed

- rakun 0.3.1 - Bump the version of rakun.

## 1.1.0 — Covers offline, migration and rakun 0.3.0

### Added

- The menu shows the version of rakun at its end (rakun's web; Relic lets the `getRakunVersion` call through).
- Covers are kept in `~/.cache/relic/images` (up to 300 MB, least recently used go first), so the library shows them without a connection and does not download them again on every start. Each cover is saved at most 600 px wide (JPEG quality 80, same format and name), recompressed in the background, so many more fit.
- `scripts/install.sh`: `curl … | bash` installer. Downloads the latest AppImage to `~/.local/bin/Relic` (removing the old `relic.AppImage`), checks its sha256, and adds it to Steam with the grids in `grids/`.
- On start, before rakun exists, Relic moves the previous Relic's files to rakun's places when `~/.config/relic` is there and `~/.config/rakun` is not: `~/.local/share/relic` becomes `~/.local/share/rakun` (a link keeps the old name working for the Steam shortcuts), and the stores' sessions, installed games and settings are copied to `~/.config/rakun`. The old `~/.config/relic` is deleted once the copy is checked, and `~/.local/share/relic` once no Steam shortcut of rakun's list runs a script under it.

### Changed

- README: «Automatic installation» (the `curl` command) and «Installation» (the AppImage from the releases) are now two sections, with the cover cache and the migration in the feature list.
- rakun 0.3.0 (the interface and the rakun inside the AppImage): `rakunctl self-update`, runner options in `Launcher_games.ini`, and Steam shortcuts recognised by `steamAppId` or runner instead of by title. Before that, 0.2.0 brought less inherited code and a download queue in `~/.config/rakun/download-manager.json`.

## 1.0.0 — Console-mode client for rakun

Relic is now a console-mode client for [rakun](https://github.com/FranjeGueje/rakun/), made for a gamepad. It replaces the old desktop app.

### Added

- The interface is rakun's web, shared through the `vendor/rakun` submodule (`scripts/init-ui.sh` fetches it).
- Library of Epic, GOG, Amazon and Zoom, navigable with a gamepad or the keyboard; install, update, repair, uninstall, import a game from a folder, choose between the Windows and the Linux build, downloads panel.
- Login to the stores in a window of the app.
- Menu: accounts, download and Proton folders, SteamGridDB key, download language, and the helper binaries rakun needs.
- rakun inside the AppImage, run on Electron's own Node: nothing to install, and it stops with the app.
- AppImage that leaves nothing behind in `~/.config` or `~/.cache`: the only files that stay are rakun's, the tool that manages the libraries.
