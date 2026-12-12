<div align="center">

<img src="README/title.png" alt="Wave Launcher" width="1000">

<p>
<a href="https://github.com/WaveLauncher/WaveLauncher/releases"><img src="https://img.shields.io/github/downloads/WaveLauncher/WaveLauncher/total?label=downloads&style=for-the-badge&color=085e5e&labelColor=black" alt="Downloads"></a>&nbsp;
<a href="https://discord.gg/AFhRYrrUne"><img src="https://img.shields.io/discord/1494750423297560606?label=discord&logo=discord&logoColor=white&style=for-the-badge&color=5865F2&labelColor=black" alt="Discord"></a>&nbsp;
<a href="https://www.patreon.com/cw/WaveLauncher"><img src="https://img.shields.io/badge/support%20us-patreon-F96854?style=for-the-badge&logo=patreon&logoColor=white&labelColor=black" alt="Patreon"></a>&nbsp;
<a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https%3A%2F%2Fgithub.com%2FWaveLauncher%2FWaveLauncher"><img src="https://img.shields.io/badge/obtainium-add-6238b4?style=for-the-badge&logo=obtainium&logoColor=white&labelColor=black" alt="Add to Obtainium"></a>
</p>

</div>

---

Wave Launcher brings an XMB-inspired visual shell to Android, with a focus on **gamepad-friendly navigation** and a personal library for games, apps, and multimedia. Choose a visual shell, make it your own with themes and backgrounds, and keep your collection and activity together in one place.

> [!NOTE]
> Wave Launcher is a **frontend**, not an emulator. It does not include games, BIOS files, or emulators. Install and configure any emulators and provide your own legally obtained game files.

## Screenshots

<a href="README/website-theme-settings.webp"><img align="left" width="40%" src="README/website-theme-settings.webp" alt="Theme Settings selected in the XMB with a LittleBigPlanet theme"></a>
<strong>Theme Settings</strong><br>
Change the visual shell, themes, background and UI from the launcher’s settings.
<br clear="left">

<a href="README/website-scrapers.webp"><img align="left" width="40%" src="README/website-scrapers.webp" alt="Scraper sources list with Steam selected"></a>
<strong>Scrapers</strong><br>
Choose where Wave Launcher finds game artwork, metadata, and jingles.
<br clear="left">

<a href="README/website-activity-overview.webp"><img align="left" width="40%" src="README/website-activity-overview.webp" alt="Activity Overview showing playtime totals, session statistics and playtime by game"></a>
<strong>Activity Overview</strong><br>
Total playtime, sessions, average and longest session, streak, and a breakdown of playtime by game.
<br clear="left">

<a href="README/website-trophy-collection.webp"><img align="left" width="40%" src="README/website-trophy-collection.webp" alt="Trophy Collection showing trophy progress for a game"></a>
<strong>Trophy Collection</strong><br>
Browse trophies across your games and track your progress toward completing each collection.
<br clear="left">

<a href="README/website-music.webp"><img align="left" width="40%" src="README/website-music.webp" alt="Wave Launcher Music playlists showing album artwork and track counts"></a>
<strong>Music, Video & Photos</strong><br>
Play music in the background, watch video with full controller support and audio or subtitle track selection, and browse photos in a slideshow. Playlists and network media servers are supported too.
<br clear="left">

<a href="README/website-es-de.webp"><img align="left" width="40%" src="README/website-es-de.webp" alt="ES-DE inventory showing games found in the selected ROM folder"></a>
<strong>ES-DE Migration</strong><br>
Review the ES-DE inventory and choose a ROM folder before importing.
<br clear="left">

## Install & Updates

Download the latest APK from the [Releases page](https://github.com/WaveLauncher/WaveLauncher/releases/latest) and install it on your Android device. For future updates, open **Settings 🡲 System Updates** in the app. The updater can check for and install new Wave Launcher releases.
  
## Features

### Controller & Navigation

- XMB-style navigation designed around gamepads and touch.
- Support for PlayStation, Xbox and Nintendo controllers.
- Controller-specific prompts, customizable button layouts, AB / XY swapping, and a gamepad-friendly on-screen keyboard.
- On-Screen Controller for devices that do not have a physical controller.

### Game Libraries

- Organize platforms, collections, favorites and recently played games.
- Connect multiple SD cards, storage mediums and directories, and hotswap between them.
- Storage labels, icons, hot-swap support, and external-storage autorun.inf support.
- Per-platform and per-game emulator assignments.

### Scraping & Achievements

- Game Metadata scraping through services including [SteamGridDB](https://www.steamgriddb.com/), [ScreenScraper](https://www.screenscraper.fr/), [RetroAchievements](https://retroachievements.org/), [Hasheous](https://hasheous.org/), Google Play, and Web Search.
- Multi-language scraper support.
- RetroAchievements and Dusklight (TwilitRealm) achievement tracking.

### Media & Customization

- Built in players/viewers for video, music, and photos.
- Background music, coldboot sounds, and separate volume controls.
- Wallpaper styles, color customization, brightness controls, and custom fonts.
- Interface scaling, text sizing, status bar options, boot logos, and custom UI sounds.

### Device Integration

- Dual-screen layouts with per-screen orientation, app placement, screen swapping, and docked mode.
- Wave Workspace, a web server that allows you to browse your device files and create and live-test themes.
- Quick first-run setup, custom paths, and existing-file detection.
- Migrate from ES-DE or start fresh.


### Metadata Sources

- **ScreenScraper:** https://www.screenscraper.fr/ - Requires Account
- **SteamGridDB:** https://www.steamgriddb.com/ - Requires API Key
- **RetroAchievements:** https://retroachievements.org/ - Requires Account and Web API Key
- **Hasheous:** https://hasheous.org/
- **iiDB:** https://accounts.iisu.network/ Requires API Key
- **Google Play:** https://play.google.com/store/games
- **TheGamesDB:** https://thegamesdb.net/ - Requires API Key
- **IGDB:** https://www.igdb.com/ - Requires Twitch Client ID and Client Secret
- **LaunchBox:** https://gamesdb.launchbox-app.com/
- **Steam:** https://store.steampowered.com/
- **Game Asset Scraper:** Scrapes Android, PSP, PSP Minis, PS3, Nintendo DS, Nintendo DSi, DSiWare, and Nintendo 3DS game media
- **Jingles:** Community-provided Cocoon Jingles provides short sounds for games

### Third-Party Licenses

Wave Launcher is not open source and is not released under the LGPL. This repository is public, but no open-source license is granted for the Wave Launcher application itself.

The app uses third-party components under their own licenses:

- [FFmpeg](https://ffmpeg.org/) ([LGPL-2.1](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html))
- [AndroidX Media3](https://developer.android.com/media/media3) ([Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0))

Using FFmpeg under the LGPL does not make Wave Launcher open source or require the rest of the app to be licensed under the LGPL. The corresponding acknowledgements and license texts are available in the app under **About > Licenses**.
