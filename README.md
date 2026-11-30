# YTTA — YouTube Music in the Terminal

Search, pick, and play YouTube audio straight from your terminal. `yt-dlp` resolves the stream, `mpv` plays it, and YTTA drives both over mpv's JSON IPC.

## Download

Grab the binary for your OS from [Releases](https://github.com/zafranf/ytta/releases):

| Platform | Binary |
|---|---|
| macOS (Apple Silicon) | `ytta` |
| macOS (Intel) | `ytta-darwin-amd64` |
| Linux x86-64 | `ytta-linux-amd64` |
| Linux ARM64 | `ytta-linux-arm64` |
| Windows x64 | `ytta-windows-amd64.exe` |
| Windows ARM64 | `ytta-windows-arm64.exe` |

```bash
chmod +x ytta
./ytta --browser firefox
```

**Test status:** macOS (Apple Silicon + Intel) and Linux (ARM64) are verified end to end — search, resolve, playback, pause, and stop all work. Windows binaries are build-verified only: input handling, key bindings, and the mpv named-pipe IPC have not been run on real Windows yet. Treat Windows as beta. The Windows dependency bootstrap was exercised for real (pinned `yt-dlp.exe` and the `mpv` 7z download + extraction, both producing valid PE binaries), but only from macOS — not executed on Windows itself.

## Requirements

- **yt-dlp** — search, metadata, and stream URL resolution
- **mpv** — audio playback plus the IPC socket YTTA talks to

```bash
# macOS
brew install yt-dlp mpv

# Debian / Ubuntu
sudo apt install yt-dlp mpv

# Windows
winget install yt-dlp mpv
```

YTTA checks both on startup and prints the matching install command if one is missing.

On Windows there is nothing to install: if `yt-dlp` or `mpv` is not on `PATH`, YTTA downloads pinned builds into `%LOCALAPPDATA%\ytta\bin` on first run (~55 MB download, ~150 MB unpacked) and uses them automatically. Pinned versions ship inside each release — when upstream breaks them, a new YTTA release carries the fix.

Keep `yt-dlp` current (`yt-dlp -U` or `brew upgrade yt-dlp`). Old builds hand out googlevideo URLs that fail with HTTP 403 and playback never starts.

## Usage

```bash
./ytta                              # search mode
./ytta --browser firefox::Personal  # cookies from a specific Firefox profile
./ytta --browser none               # no cookies at all
./ytta --random jazz --autoplay-limit 25
./ytta --volume 70
```

### Options

| Flag | Description |
|---|---|
| `--browser <name>` | Browser cookie source for yt-dlp (`chrome`, `firefox`, `safari`, `edge`, `firefox::ProfileName`). `none` runs without cookies. |
| `--random` | Autoplay random top hits as a seed. |
| `--random <query>` | Autoplay a random mix built from the given query. |
| `--autoplay-limit <n>` | Total tracks to play before autoplay stops (default 50). |
| `--volume <n>` | Initial volume percentage (default 80). |
| `--help` | Show the built-in help. |

### Playback controls

| Key | Action |
|---|---|
| `Space` / `P` | Pause / resume |
| `N` | Next track |
| `Q` | Stop and go back to search |
| `M` | Toggle mute |
| `Left` / `Right` | Seek -5s / +5s |
| `Up` / `Down` | Volume +2% / -2% |
| `Ctrl+S` | In-app queue search (play next / add to queue) |
| `Ctrl+C` | Same as `Q` |

## Notes

- Cookies are optional. If resolving with cookies fails — a known yt-dlp regression with logged-in clients — YTTA silently retries anonymously, so public tracks keep playing. Use `--browser none` to skip the cookie path entirely (CI, containers, machines without a browser profile).
- Login-gated or age-restricted tracks still need a browser whose session is signed in to YouTube.
- Playback seeks only inside what mpv has buffered; YTTA streams the resolved URL instead of downloading the whole track first.
