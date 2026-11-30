<h1 align="center">ytplay</h1>

<p align="center">
  <b>YouTube in your terminal. Search, listen, watch, and never leave the TUI.</b><br>
  One bash script on top of fzf, mpv and yt-dlp.
</p>

<p align="center">
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/version-3.1-brightgreen" alt="Version 3.1"></a>
  <img src="https://img.shields.io/badge/platform-macOS-lightgrey" alt="macOS">
  <img src="https://img.shields.io/badge/shell-bash%203.2+-green" alt="bash 3.2+">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license"></a>
</p>

## Why

Most terminal YouTube tools make you pick a video, play it, and then start over. ytplay stays open: the music keeps playing in the background while you search for the next thing, queue it, or watch it in the preview pane or full screen, all from the same screen and with single-key shortcuts.

## Features

- **A TUI you never leave** - Search again, filter, change the period, play something else. The list stays open until you quit.
- **Background audio** - Pause, seek, skip and queue from the list while you keep browsing.
- **Video in the preview pane** - `Space` plays the video where the thumbnail was, while the list stays usable (Kitty graphics: Rex, kitty, Ghostty).
- **Full screen without reload** - `t` switches the same playing video to full screen and back, keeping the position. True-color blocks on terminals without Kitty graphics.
- **One player** - Audio, pane video and full screen share one mpv: switching between them never reloads the stream.
- **Status above the preview** - The preview's top border shows what is playing, the position and the queue, and while a video loads what the player is waiting for (resolving, YouTube's wait, opening, buffering) and why a video failed.
- **Video in a window** - When you want a separate window, one key opens mpv at the current position.
- **Thumbnails in the preview pane** - Next to the title and description, on terminals with Kitty graphics.
- **Playlists on the fly** - Tick several results with `Tab`, play them, add more to the queue later.
- **Newest first** - Results are listed from the most recent to the oldest, with each video's age; `o` switches to YouTube's relevance order and back.
- **Period filter** - All time, today, this week, this month, this year, using YouTube's own upload-date filter.
- **Single-key shortcuts** - Navigation mode where letters are commands; `?` lists them all.
- **Follows your theme** - No forced background, columns adapt to the terminal width.
- **One file** - A single bash script you can read and change.

## Install

```bash
curl -fsSL https://raw.githubusercontent.com/iamthemediagit/ytplay-youtube-terminal/main/install.sh | bash
```

Or from a clone:

```bash
git clone https://github.com/iamthemediagit/ytplay-youtube-terminal.git
cd ytplay-youtube-terminal
./install.sh
```

The installer needs macOS and [Homebrew](https://brew.sh). It installs the missing dependencies (`yt-dlp`, `fzf`, `mpv`, `jq`), copies `ytplay` to `~/.local/bin` and adds that directory to your PATH if needed.

<details>
<summary>Manual install</summary>

```bash
brew install yt-dlp fzf mpv jq
mkdir -p ~/.local/bin
cp bin/ytplay ~/.local/bin/
chmod +x ~/.local/bin/ytplay
```

fzf 0.63 or newer is required.
</details>

## Usage

```bash
ytplay                          # open the app and type a search
ytplay "lofi hip hop"           # start with a search
ytplay "documentary" 50         # more results
ytplay "tech news" --today      # period: --today --week --month --year
```

## Keys

The list is in navigation mode: every shortcut is a single key.

| Key | Action |
|-----|--------|
| `Enter` | Play now, as audio in the background (replaces the queue); on the playing row, hides the picture |
| `a` | Add to the queue (keeps playing) |
| `Tab` | Tick several, then `Enter` or `a` |
| `Space` | Video in the preview pane; on the playing row, pause / resume |
| `n` / `p` | Next / previous track |
| `←` / `→` | Seek -/+ 10s |
| `x` | Stop, the thumbnail comes back |
| `t` | Full screen on / off, same video, no reload |
| `v` | Video in a window, from the current position |
| `s` | New YouTube search |
| `/` | Filter the current results |
| `f` | Cycle the period: all time, today, week, month, year |
| `o` | Sort the results: newest first (default) or relevance |
| `Esc` | Clear the filter and the selection |
| `?` | Help |
| `q` | Quit |

`s` and `/` open a text prompt: type, then `Enter` to confirm or `Esc` to cancel. In full screen, `t` or `q` brings you back, `Space` pauses, `←` / `→` seek and `n` / `p` change track.

## Video modes

| Mode | Key | Rendering | Works in |
|------|-----|-----------|----------|
| Preview pane | `Space` | Real pixels (`mpv --vo=kitty`, shared-memory frames) | Rex, kitty, Ghostty |
| Full screen | `t` | Real pixels with Kitty graphics, true-color half blocks (`--vo=tct`) otherwise | Any true-color terminal |
| Window | `v` | Regular mpv window | Everywhere |

The pane and full screen use the same mpv as the audio, so switching between audio, pane and full screen keeps the stream and the position. The stream is capped at 1080p and 30 fps; `YTPLAY_VIDEO_HEIGHT=720` or `480` is lighter on the CPU. Without Kitty graphics, `Space` plays and pauses audio and `t` shows the video in true-color blocks.

## Configuration

```bash
YTPLAY_VIDEO_HEIGHT=720                   # max video height (default 1080; 720 or 480 are lighter)
YTPLAY_VIDEO_FPS=24                       # max frame rate (default 30)
YTPLAY_FAST_START=1                       # prefer HLS streams, which skip YouTube's wait (off by default)
YTPLAY_VIDEO_ID=0                         # send each video frame as a new image instead of replacing one
YTPLAY_THUMBS=0                           # disable thumbnails and pane video (1 forces them)
YTPLAY_MPV_OPTS="--shuffle --volume=70"   # extra options for every mpv instance
```

## Good to know

- Playback takes a few seconds to start: the preview's top border shows the current step. YouTube sometimes asks players to wait a few seconds before a stream is available; `YTPLAY_FAST_START=1` avoids that wait when an HLS stream exists.
- Audio and video come from the same stream, so the video is downloaded even when you only listen. Use `YTPLAY_VIDEO_HEIGHT=480` to keep that small.
- Thumbnails and the pane video need a terminal with the Kitty graphics protocol. Everything else works without it.
- YouTube changes often. If searches fail or return nothing, update yt-dlp first: `brew upgrade yt-dlp`.
- macOS only for now.

## Contributing

Issues and pull requests are welcome. The whole program is `bin/ytplay`; `CLAUDE.md` describes how it is put together.

## License

[MIT](LICENSE)

Built on [yt-dlp](https://github.com/yt-dlp/yt-dlp), [fzf](https://github.com/junegunn/fzf), [mpv](https://mpv.io) and [jq](https://jqlang.github.io/jq/).
