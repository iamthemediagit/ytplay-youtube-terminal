<h1 align="center">ytplay</h1>

<p align="center">
  <b>YouTube in your terminal. Search, listen, watch, and never leave the TUI.</b><br>
  One bash script on top of fzf, mpv and yt-dlp.
</p>

<p align="center">
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/version-3.0-brightgreen" alt="Version 3.0"></a>
  <img src="https://img.shields.io/badge/platform-macOS-lightgrey" alt="macOS">
  <img src="https://img.shields.io/badge/shell-bash%203.2+-green" alt="bash 3.2+">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license"></a>
</p>

## Why

Most terminal YouTube tools make you pick a video, play it, and then start over. ytplay stays open: the music keeps playing in the background while you search for the next thing, queue it, or switch to video, all from the same screen and with single-key shortcuts.

## Features

- **A TUI you never leave** - Search again, filter, change the period, play something else. The list stays open until you quit.
- **Background audio** - Pause, seek, skip and queue from the list while you keep browsing.
- **Video inside the terminal** - True-color blocks in any true-color terminal, or real pixels through the Kitty graphics protocol (Rex, kitty, Ghostty).
- **Video in a window** - When you want the full picture, one key opens mpv.
- **Thumbnails in the preview pane** - Next to the title and description, on terminals with Kitty graphics.
- **Playlists on the fly** - Tick several results with `Tab`, play them, add more to the queue later.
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
| `Enter` | Play now, as audio in the background (replaces the queue) |
| `a` | Add to the queue (keeps playing) |
| `Tab` | Tick several, then `Enter` or `a` |
| `Space` | Pause / resume |
| `n` / `p` | Next / previous track |
| `←` / `→` | Seek -/+ 10s |
| `x` | Stop audio |
| `v` | Video in a window |
| `t` | Video in the terminal (true-color blocks) |
| `h` | Video in the terminal, HD (Kitty graphics) |
| `s` | New YouTube search |
| `/` | Filter the current results |
| `f` | Cycle the period: all time, today, week, month, year |
| `Esc` | Clear the filter and the selection |
| `?` | Help |
| `q` | Quit |

`s` and `/` open a text prompt: type, then `Enter` to confirm or `Esc` to cancel. In terminal video, `q` brings you back to the list.

## Video modes

| Key | Rendering | Works in |
|-----|-----------|----------|
| `t` | True-color half blocks (`mpv --vo=tct`) | Any true-color terminal |
| `h` | Real pixels (`mpv --vo=kitty`, shared-memory frames) | Rex, kitty, Ghostty |
| `v` | Regular mpv window | Everywhere |

Terminal modes cap the stream at 720p. If HD playback stutters, shrink the picture: `YTPLAY_HD_SCALE=60 ytplay` draws it at 60% of the terminal, centered.

## Configuration

```bash
YTPLAY_HD_SCALE=60                        # HD picture at 60% of the terminal
YTPLAY_THUMBS=0                           # disable thumbnails (1 forces them)
YTPLAY_MPV_OPTS="--shuffle --volume=70"   # extra options for every mpv instance
```

## Good to know

- Audio takes a few seconds to start while the stream is resolved.
- Thumbnails and HD video need a terminal with the Kitty graphics protocol. Everything else works without it.
- YouTube changes often. If searches fail or return nothing, update yt-dlp first: `brew upgrade yt-dlp`.
- macOS only for now.

## Contributing

Issues and pull requests are welcome. The whole program is `bin/ytplay`; `CLAUDE.md` describes how it is put together.

## License

[MIT](LICENSE)

Built on [yt-dlp](https://github.com/yt-dlp/yt-dlp), [fzf](https://github.com/junegunn/fzf), [mpv](https://mpv.io) and [jq](https://jqlang.github.io/jq/).
