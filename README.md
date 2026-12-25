# Ne Yapsam?

*What shall we do today?* An Android app that keeps your games, movies, series, recipes, books, music and activities in one place and picks one for you when you cannot decide.

[Türkçe README](README.tr.md)

<p align="center"><img src="docs/home.png" width="320" alt="Home screen"></p>

## Download

**[Download the latest APK](https://github.com/canyetiskin/neyapsam-app/releases/latest)** (file `NeYapsam.apk` under Assets)

1. Open the link on your phone and download `NeYapsam.apk`.
2. Open the file. When Android asks, allow installing apps from this source.
3. Open **Ne Yapsam?** and follow the three-step welcome screen.

Requires Android 7.0 or newer. Updating: install the new APK over the old one; if Android refuses, uninstall first (back up with Settings, Backup before you do).

The source code is private. This repository holds the downloads and documentation.

## Features

- **Pick one for me.** Rolls a dice over your own lists. Hide finished items, draw only from favorites, choose which sections take part. Your choice becomes "today's pick" with a daily streak.
- **Seven sections.** Games, movies, series, food, books, music and activities. Turn off the ones you do not use.
- **Search and add.** Type a name and add it with its cover, or add by hand (your own photo for recipes, an emoji for activities). Covers can be replaced with your own picture.
- **Series progress.** Save season and episode and step to the next one with a tap.
- **Ratings, notes, favorites and platform tags.**
- **Open on your PC.** With a small bridge program on your computer, the app starts the chosen game (Steam, Epic, GOG or an `.exe`), opens an album search in Spotify, or runs a Google search such as `the 100 2.sezon 1.bölüm`.
- **Statistics, global search, daily reminder, backup and restore.**
- **Light, dark or automatic theme, six accent colors, five languages** (Türkçe, English, Deutsch, Español, Français).
- **Private by design.** No account, no ads, no tracking. Data stays on the phone; the internet is used only when you search by name.

<p align="center"><img src="docs/pick.gif" width="260" alt="Picking with the dice"> &nbsp; <img src="docs/add.gif" width="260" alt="Searching and adding a game"></p>

## Screenshots

Cover art in the screenshots is generated placeholder artwork, not real covers.

| | |
|---|---|
| <img src="docs/category.png" width="300"><br>A section with filters and sorting | <img src="docs/detail.png" width="300"><br>Item details, platform, PC launch, notes |
| <img src="docs/pick.png" width="300"><br>The dice result | <img src="docs/stats.png" width="300"><br>Statistics |
| <img src="docs/quickadd.png" width="300"><br>Quick add from the bottom bar | <img src="docs/home-light.png" width="300"><br>Light theme |

## Using the app

| Action | How |
|---|---|
| Add something | Open a section and tap **+**, or tap **+** in the bottom bar from anywhere |
| Search all lists | **Search** in the bottom bar |
| Let the app choose | **Pick one for me** on the home screen |
| Make today's pick | **I'm picking this**; complete it with the check mark |
| Change a cover | Open an item, **Change cover** |
| Back up data | Settings, **Backup**: copy or share, then paste on another phone and **Restore** |
| Help inside the app | **Help** in the bottom bar |

## Connect your PC

Lets the phone open games, Spotify and Google searches on your Windows computer. Phone and PC must be on the same Wi-Fi.

<p align="center"><img src="docs/pc.gif" width="260" alt="Connecting the PC"></p>

1. Install [Node.js](https://nodejs.org) (LTS) on the PC.
2. Download **`NeYapsam-PC-Bridge.zip`** from the [latest release](https://github.com/canyetiskin/neyapsam-app/releases/latest), unzip it and double-click **`kur.bat`**. The bridge runs in the background and starts with Windows. Allow "Private networks" if the firewall asks.
3. `bilgi.txt` opens automatically. It lists the **address** and the **code**.
4. On the phone: **Settings, Computer**. Enter the address and code, then tap **Test connection**. It should say "Connected".
5. Open a game and tap **Open on PC**, or turn on **Auto-open on PC when I pick**.

| Section | Result on the PC |
|---|---|
| Games added from Steam | Starts the game through Steam |
| Other games | The address (`epic://…`) or `.exe` path you type on the game page |
| Music | Spotify desktop, album search for "artist + album" (it does not auto-play) |
| Series and movies | Default browser, Google search for "title season episode" |

Security: the bridge refuses anything without the code, locks for one minute after five wrong attempts, and only opens known launcher links, `google.com` / `open.spotify.com` pages and existing `.exe` / `.lnk` files. Do not forward port 47821 on your router. Remove it with `kaldir.bat`.

## Privacy

No account, no ads, no analytics. Lists, notes and settings stay on the phone. The internet is used only when you search by name; your search words and cover requests go to TVMaze, iTunes Search, Steam Store and Open Library (and to TMDB or RAWG if you enter your own keys). Full text: [Privacy policy](docs/privacy-policy.html).

## Credits and license

Developed by **Can Yetişkin** (CY). Contact: canyetiskin@hotmail.com

Data sources: TVMaze, Apple iTunes Search, Steam Store, Open Library, and optionally TMDB and RAWG. This product uses the TMDB API but is not endorsed or certified by TMDB. Icons: Lucide (ISC). Font: Outfit (SIL OFL). All trademarks and cover images belong to their owners.

Copyright 2026 CY. All rights reserved.
