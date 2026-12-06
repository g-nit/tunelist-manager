# TuneList Manager: transfer playlists between Plex and Jellyfin

![TuneList Manager Pro: copy music playlists between Plex and Jellyfin](screenshots/banner.png)

[![Latest release](https://img.shields.io/github/v/release/g-nit/tunelist-manager?label=release&color=f0a500)](https://github.com/g-nit/tunelist-manager/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/g-nit/tunelist-manager/total?label=downloads&color=blue)](https://github.com/g-nit/tunelist-manager/releases)
[![Windows](https://custom-icon-badges.demolab.com/badge/Windows-0078D6?logo=windows11&logoColor=white)](#download)
![macOS](https://img.shields.io/badge/macOS-000000?logo=apple&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
[![Docker](https://img.shields.io/badge/Docker-ghcr.io-2496ED?logo=docker&logoColor=white)](#download)
![Plex](https://img.shields.io/badge/Plex-EBAF00?logo=plex&logoColor=black)
![Jellyfin](https://img.shields.io/badge/Jellyfin-00A4DC?logo=jellyfin&logoColor=white)
[![License: Free + Pro](https://img.shields.io/badge/License-Free%20%2B%20Pro-lightgrey)](LICENSE.txt)
[![GitHub stars](https://img.shields.io/github/stars/g-nit/tunelist-manager?style=flat&color=yellow)](https://github.com/g-nit/tunelist-manager/stargazers)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-gnit-FFDD00?logo=buymeacoffee&logoColor=black)](https://www.buymeacoffee.com/gnit)

**Move your music playlists from Plex to Jellyfin, or from Jellyfin to Plex, in a few clicks.**
TuneList Manager is a desktop app (Windows, macOS, Linux and Docker) that copies playlists from one media
server to the other and matches every song by its metadata, so it works even when the two libraries are organised
differently and the file paths don't match. You also get a report of what matched and what didn't.

**Free:** a playlist manager for both servers. Bulk rename, merge, de-duplicate, back up, restore, import and
export playlists (M3U8, CSV, JSON), and delete many at once.
**TuneList Pro:** adds *Copy to server*, the playlist transfer between Plex and Jellyfin
([get Pro](https://buy.polar.sh/polar_cl_FICa2MTird93jqPRln3s8JhOqmNietp1INikj4eDafJ), one-time purchase).

![TuneList Manager, light](screenshots/light.png)

## Download

Get the latest build from the **[Releases](../../releases/latest)** page.

| System | File | Notes |
|---|---|---|
| Windows 10/11 | `TuneList-Manager-Windows.exe` | Double-click to run. Windows may show a SmartScreen warning because the program isn't code-signed yet: choose *More info*, then *Run anyway*. |
| macOS | `TuneList-Manager-macOS.zip` | Unzip, then right-click the app and choose *Open* the first time (it isn't notarised yet). |
| Linux, PC or server (x86-64) | `TuneList-Manager-Linux-x86_64.tar.gz` or `tunelist-manager_<version>_amd64.deb` | Unpack and run `./TuneList-Manager`, or `sudo apt install ./tunelist-manager_*_amd64.deb` for a menu entry. |
| Raspberry Pi 3/4/5 on 64-bit OS, ARM64 Linux | `TuneList-Manager-Linux-aarch64.tar.gz` or `tunelist-manager_<version>_arm64.deb` | Same steps. `uname -m` says `aarch64`. |
| Raspberry Pi 2/3/4/5 on 32-bit OS | `TuneList-Manager-Linux-armv7l.tar.gz` or `tunelist-manager_<version>_armhf.deb` | Same steps. `uname -m` says `armv7l`. The original Pi 1 and Zero aren't supported. |
| Docker (NAS, server, Raspberry Pi) | `ghcr.io/g-nit/tunelist-manager` | The same window in your browser. Works on x86-64, ARM64 and ARMv7. See below. |

Linux files need Debian 12, Ubuntu 22.04, Raspberry Pi OS Bookworm or newer, with a desktop. On an older system or a Pi without a desktop, use Docker.

Every release includes `SHA256SUMS.txt` so you can check your download.

## See it in action

**Copy playlists from Plex to Jellyfin** (TuneList Pro)

![Copying playlists from Plex to Jellyfin](screenshots/tunelist-copy-plex-to-jellyfin.gif)

**Preview with a dry run first, so nothing changes until you're happy** (TuneList Pro)

![Dry run preview before copying](screenshots/tunelist-copy-dry-run.gif)

Every copy ends with a plain-language results window: a progress bar and cover for each playlist, how many songs
matched, and a "Songs not found" tab you can save as a spreadsheet.

**Browse your server's music right inside the app** (free)

![Browsing artists and albums, then adding songs to a playlist with a right-click](screenshots/tunelist-browse-music.gif)

Music is its own section in the main window. Pick **Artists**, **Albums** or **Songs** from the View menu, and choose
small, medium or large covers. Artist photos and album covers load only for what is on screen, so even a huge
library stays smooth, and nothing is fetched until you open the section, so the app still starts fast.

![Artists with their pictures](screenshots/music-artists.png)

Open an album to see its cover and songs. **Play** opens the song in your default player. To add songs, right-click
them and pick a playlist from the list, or start a new one.

![An album with its songs](screenshots/music-album.png)

**Right-click almost anything** to save trips across the screen: playlists (edit, rename, merge, sort, copy, export,
delete), artists, albums and songs.

![The right-click menu for a playlist](screenshots/right-click-menu.png)

**Clean up lots of playlists at once** (free)

![Removing duplicate tracks, renaming and merging playlists](screenshots/tunelist-bulk-manage-playlists.gif)

## Transfer playlists between Plex and Jellyfin (TuneList Pro)

Switching servers, or running both? Plex and Jellyfin can't import each other's playlists, and a plain M3U file
breaks as soon as the folder paths differ. TuneList Manager reads the playlist from one server, finds each song in
the other server's library, and builds the playlist there.

- **Plex to Jellyfin and Jellyfin to Plex.** Pick one or many playlists and copy them in one go.
- **Matches by metadata, not file path.** It tries the MusicBrainz id first, then artist, album and title with the
  track length, then looser matches, so it works with different folder layouts and file names.
- **See what was missed.** A report lists the songs that matched and the ones that couldn't be found.
- **Safe to try.** Use *Dry run* to preview a copy before anything is written, and *Retry failed* for the rest.
- Works with several saved servers, Plex Home users, and Jellyfin users other than your own (admin).

**Copy to server is part of TuneList Pro**, a one-time purchase from [Polar](https://buy.polar.sh/polar_cl_FICa2MTird93jqPRln3s8JhOqmNietp1INikj4eDafJ).
After buying, paste the license key you receive into *Settings, TuneList Pro* in the app and choose *Activate*.
The app checks the key online with Polar when you activate it, then once a week, and keeps working offline
for a month between checks. Everything else in the app is free and needs no key.

## What the free version does

- Tick playlists, then clear their tracks, delete them, rename in bulk, merge, duplicate, remove repeated tracks or sort.
- **Music section:** browse artists, albums and songs with pictures and covers, play a song, and add songs or whole albums to an existing or new playlist. Nothing loads until you open it.
- **Right-click menus** on playlists, artists, albums and songs, with one-click "add to playlist" lists.
- Edit one playlist by hand: remove, re-order, and add tracks by searching your library. Playlist covers are shown.
- Safety first: an automatic backup before anything destructive, **dry run**, **Cancel**, **Retry failed**, and a saved log. Backups can be imported back.
- Import and export M3U8, CSV and JSON.
- Several saved servers. Jellyfin: password, API key or Quick Connect. Plex: sign in through plex.tv, including Plex Home users. Jellyfin admins can manage other users' playlists.
- Light and dark mode. Music playlists only for now.

![TuneList Manager, dark](screenshots/dark.png)

## Docker

The same window, in your browser. Good for a NAS or home server.

**Docker Compose** (save as `compose.yml`, change the password, then run `docker compose up -d`):

```yaml
services:
  tunelist:
    image: ghcr.io/g-nit/tunelist-manager:latest
    container_name: tunelist
    ports:
      - "6080:6080"                  # then open http://<your-machine>:6080
    environment:
      - VNC_PASSWORD=change-me       # the password the browser asks for
    volumes:
      - ./tunelist-data:/config      # settings, backups and logs
    user: "1000:1000"                # the tunelist-data folder must be writable by this user
    restart: unless-stopped
```

**Or a single command:**

```
docker run -d --name tunelist -p 6080:6080 \
  -e VNC_PASSWORD=choose-a-password \
  -v tunelist-data:/config \
  ghcr.io/g-nit/tunelist-manager:latest
```

Open `http://<your-machine>:6080` and enter the password. If you leave `VNC_PASSWORD` out, a random one is
printed in the container log (`docker logs tunelist`).

- The password protects the window, because it holds your server sign-ins. Don't expose port 6080 to the internet
  without a reverse proxy and HTTPS.
- Settings, backups and logs live in `/config`. With the compose file above that is the `tunelist-data` folder next
  to it; on a Synology NAS, create the folder first and give user id 1000 write access to it.

## Privacy

The program talks only to the servers you add, and to plex.tv when you sign in to Plex. No analytics, no telemetry.
If you activate TuneList Pro, your license key is sent to Polar (api.polar.sh) to check it, and nothing else.
Passwords are never stored. Sign-in tokens are encrypted with Windows' own protection on Windows; on macOS, Linux
and Docker they are kept in a settings file that only your user account can read (not encrypted).

## Supported servers

Built against the documented Jellyfin (10.8 and newer) and Plex Media Server APIs. **Try a copy or delete on a
throwaway playlist first** and report anything odd under *Issues*. Plex smart playlists can't be edited track by track,
and Plex can't hold an empty playlist.

## Support the project

If TuneList Manager saved you time, a coffee is always appreciated. Thank you!

<a href="https://buymeacoffee.com/gnit"><img src="screenshots/buy-me-a-coffee.png" alt="Buy me a coffee" width="200"></a>

## Licence

The free features are free to use; *Copy to server* needs a TuneList Pro license key. The source code is private. See [LICENSE.txt](LICENSE.txt). Not affiliated with or endorsed by Jellyfin or Plex.
