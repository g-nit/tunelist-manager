# TuneList Manager

Tidy, back up and move your music playlists on **Jellyfin** and **Plex**, and copy playlists
between the two, even when the two libraries don't contain the same files.

![TuneList Manager, light](screenshots/light.png)

## Download

Get the latest build from the **[Releases](../../releases/latest)** page.

| System | File | Notes |
|---|---|---|
| Windows 10/11 | `TuneList-Manager-Windows.exe` | Double-click to run. Windows may show a SmartScreen warning because the program isn't code-signed yet: choose *More info*, then *Run anyway*. |
| macOS | `TuneList-Manager-macOS.zip` | Unzip, then right-click the app and choose *Open* the first time (it isn't notarised yet). |
| Linux, PC or server (x86-64) | `TuneList-Manager-Linux-x86_64.tar.gz` or `tunelist-manager_<version>_amd64.deb` | Unpack and run `./TuneList-Manager`, or `sudo apt install ./tunelist-manager_*_amd64.deb` for a menu entry. |
| Raspberry Pi 3/4/5 on 64-bit OS, ARM64 Linux | `TuneList-Manager-Linux-aarch64.tar.gz` or `tunelist-manager_<version>_arm64.deb` | Same steps as above. Check with `uname -m`: it says `aarch64`. |
| Raspberry Pi 2/3/4/5 on 32-bit OS | `TuneList-Manager-Linux-armv7l.tar.gz` or `tunelist-manager_<version>_armhf.deb` | Same steps. `uname -m` says `armv7l`. The original Pi 1 and Zero aren't supported. |
| Docker (NAS, server, Raspberry Pi) | `ghcr.io/g-nit/tunelist-manager` | The same window in your browser. Works on x86-64, ARM64 and ARMv7. See below. |

Every release includes `SHA256SUMS.txt` so you can check your download.

Linux files need Debian 12, Ubuntu 22.04, Raspberry Pi OS Bookworm or newer, with a desktop (they open a normal window). On an older system or a Pi without a desktop, use Docker.

## What it does

- Tick playlists, then clear their tracks, delete them, rename in bulk, merge, duplicate, remove repeated tracks or sort.
- Edit one playlist by hand: remove, re-order, and add tracks by searching your library. Playlist covers are shown.
- **Copy playlists Plex to Jellyfin and back.** Songs are matched by metadata (MusicBrainz id, artist, album, title, length), and you get a report of what matched and what didn't.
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

Free to use; the source code is private. See [LICENSE.txt](LICENSE.txt). Not affiliated with or endorsed by Jellyfin or Plex.
