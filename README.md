# 🎧 ytplay - YouTube Terminal Player

> Simple, powerful, and native YouTube player for the terminal using fzf + mpv + yt-dlp

[![Platform](https://img.shields.io/badge/platform-macOS-lightgrey)](https://www.apple.com/macos/)
[![Shell](https://img.shields.io/badge/shell-bash-green)](https://www.gnu.org/software/bash/)
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![Version](https://img.shields.io/badge/version-3.0-brightgreen)](CHANGELOG.md)

![ytplay demo](https://img.shields.io/badge/demo-coming_soon-orange)

## ✨ Features

### 🆕 NEW in v3.0 - a TUI you never leave
- 🔁 **Persistent interface** - Search again, change the period, play something else: the list stays open until you quit
- 🎧 **Background audio** - Music keeps playing while you browse; pause, skip, seek and queue from the list
- 📟 **Now-playing bar** - Title, position and queue position always visible, with the key cheat-sheet
- 🖼️ **Preview pane** - Thumbnail (terminals with Kitty graphics), channel, duration, views and description
- ⌨️ **Single-key shortcuts** - No more timed question: Enter for audio, `v` / `t` / `h` for video, `?` for the full list
- 🎨 **Follows your theme** - No forced background, columns adapt to the terminal width

### v2.5
- 🖼️ **Terminal HD Mode** - Real-pixel video in the terminal via the Kitty graphics protocol (mpv --vo=kitty), full terminal size with shared-memory frames
- ⏰ **Working Temporal Filters** - `--today`, `--week`, `--month`, `--year` now use YouTube's own upload-date filter, and can be placed anywhere on the command line
- 🛡️ **Robust Parsing** - Titles containing `|` no longer break the columns; clear messages on bad arguments, empty results or a failing yt-dlp
- 📉 **Lighter Terminal Video** - Terminal modes cap the stream at 720p

### v2.4
- 🎥 **Terminal Video Mode** - Watch videos directly in terminal with true-color rendering (mpv --vo=tct)
- 🔧 **Enhanced Mode Selection** - Improved input handling for mode selection

### v2.3
- ⏰ **Temporal Filters** - Search by time period (--today, --week, --month, --year)
- 🎨 **Terminal Guru Design** - Elegant Unicode icons and cohesive color palette
- 📊 **Clean Display** - Optimized metadata presentation

### v2.1 Updates
- 🎨 **ASCII Logo** - Beautiful startup screen
- 📊 **Formatted columns** - Clean table display with Title | Duration | Views | Author
- ⏱️ **Human-readable duration** - "15min", "1h23m" instead of raw seconds
- 👁️ **View count** - See popularity at a glance ("1.5M", "234K")
- 📅 **Formatted dates** - "Jan'24", "Feb'23" for easy reading
- 📊 **Playlist counter** - Real-time position display in mpv `[2/5]`

### Core Features
- 🔍 **Interactive search** - Search YouTube with fuzzy finder (fzf)
- 🎵 **Multi-selection** - Select multiple videos to create playlists on the fly (Tab key)
- 🎮 **Playlist navigation** - Navigate between tracks from the list (`n` `p`)
- 📊 **Rich metadata** - See title, duration, uploader, and date before playing
- 🎧 **Audio-first** - Optimized for audio streaming (save bandwidth)
- 📹 **Video support** - Full video playback when needed
- ⚡ **Blazing fast** - Native Unix stack (no Python dependencies)
- 🔧 **Highly customizable** - Simple bash script you can modify

## 🎯 Quick Start

```bash
# One-line install
curl -fsSL https://raw.githubusercontent.com/iamthemediagit/ytplay-youtube-terminal/main/install.sh | bash

# Or from a clone
git clone https://github.com/iamthemediagit/ytplay-youtube-terminal.git
cd ytplay-youtube-terminal
./install.sh
```

### Usage

```bash
# Open the app and type a search
ytplay

# Or start with a search
ytplay "lofi hip hop"

# More results
ytplay "documentary" 50

# Search with temporal filter
ytplay "tech news" 20 --today
ytplay "documentaire" --week
ytplay --month "music" 30

# Direct URL
mpv --no-video "https://youtube.com/watch?v=VIDEO_ID"
```

## 🎮 Keys

Every shortcut is a single key. The list is in navigation mode: letters are commands, not text.

| Key | Action |
|-----|--------|
| `Enter` | Play now as background audio: replaces what is playing |
| `a` | Add to the queue: plays after what is already playing |
| `Tab` | Tick several videos first; `Enter`, `a`, `v`, `t`, `h` then apply to all ticked |
| `Space` | Pause / resume |
| `n` / `p` | Next / previous track |
| `←` / `→` | Seek -/+ 10s |
| `x` | Stop audio |
| `v` | Video in a window |
| `t` | Video in the terminal (true-color blocks, any true-color terminal) |
| `h` | Video in the terminal, HD (Kitty graphics: Rex, kitty, Ghostty) |
| `s` | New YouTube search |
| `/` | Filter the current results |
| `f` | Cycle the period: all time, today, week, month, year |
| `Esc` | Clear the filter and the ticks |
| `?` | Help |
| `q` | Quit |

`s` and `/` open a text prompt: type, then `Enter` to confirm or `Esc` to cancel. The bottom bar shows the frequent keys on two lines; `?` lists everything.
In terminal video, `q` brings you back to the list. Audio takes a few seconds to start while the stream is resolved.

## 📋 Requirements

- **macOS** (tested on Apple Silicon & Intel)
- [Homebrew](https://brew.sh)
- Dependencies (auto-installed by `install.sh`):
  - `yt-dlp` - YouTube extraction
  - `fzf` 0.63 or newer - Interface
  - `mpv` - Media player
  - `jq` - JSON processor

## 🚀 Installation

### Automated Install (Recommended)

```bash
git clone https://github.com/iamthemediagit/ytplay-youtube-terminal.git
cd ytplay-youtube-terminal
./install.sh
```

The script will:
1. ✅ Check dependencies
2. ✅ Install missing tools via Homebrew
3. ✅ Copy `ytplay` to `~/.local/bin` (or download it when run through `curl | bash`)
4. ✅ Add `~/.local/bin` to your PATH if missing (`~/.zshrc`, or `~/.bash_profile` for bash users)

### Manual Install

```bash
# Install dependencies
brew install yt-dlp fzf mpv jq

# Copy script
mkdir -p ~/.local/bin
cp bin/ytplay ~/.local/bin/
chmod +x ~/.local/bin/ytplay

# Add to PATH (if not already)
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

## 📚 Documentation

- **[Quick Start Guide](docs/ytplay-quickstart.md)** - Essential commands and shortcuts ⚡
- **[Complete Documentation](docs/ytplay-interactive-youtube.md)** - In-depth guide 📖
- **[mpv Keyboard Shortcuts](docs/mpv-keyboard-shortcuts.md)** - All mpv controls ⌨️
- **[Complete Summary](docs/YTPLAY-RESUME.md)** - Full feature overview 🎯

## 💡 Use Cases

### Daily listening
```bash
ytplay "podcast tech" 10 --today
# Enter to listen, keep browsing
```

### Music playlist
```bash
ytplay "pink floyd" 30
# Tab to select 5-10 tracks, Enter
# n / p to navigate
```

### Podcast series
```bash
ytplay "lex fridman podcast" 20 --week
# Tab on multiple episodes, Enter
# a to queue more while listening
```

### Terminal video experience
```bash
ytplay "nature documentary" 10 --month
# h (real pixels) in Rex, kitty or Ghostty
# t (true-color blocks) in any other terminal
# Maximize terminal for best quality
```

HD mode fills the terminal and hands frames to it through shared memory. If playback stutters, shrink the picture: `YTPLAY_HD_SCALE=60 ytplay "nature documentary"` draws it at 60% of the terminal, centered.

### Download for offline (plane mode)
```bash
# Find video with ytplay, copy URL, then:
yt-dlp -f bestaudio -x --audio-format m4a "URL"
```

## ⚙️ Configuration

### Create aliases
```bash
# Add to ~/.zshrc
alias yt='ytplay'
alias ytm='ytplay "music"'
alias ytpod='ytplay "podcast"'

source ~/.zshrc
```

### Environment variables
```bash
YTPLAY_HD_SCALE=60        # HD picture at 60% of the terminal
YTPLAY_THUMBS=0           # Disable thumbnails (1 forces them)
YTPLAY_MPV_OPTS="--shuffle --volume=70"   # Extra options for every mpv instance
```

## 🆚 Comparison

| Feature | ytplay | yewtube | mpv direct |
|---------|--------|---------|------------|
| Installation | ✅ Simple bash | ⚠️ Python deps | ✅ Native |
| Multi-selection | ✅ Tab | ❌ No | ❌ No |
| Navigation | ✅ n / p | ✅ Yes | ❌ No |
| Filtering | ✅ Powerful fzf | ⚠️ Basic | ❌ No |
| Stability | ✅ Stable | ⚠️ macOS bugs | ✅ Stable |
| Metadata | ✅ Before play | ✅ Yes | ❌ No |

**Verdict**: ytplay = Best balance simplicity/power

## 🔧 Troubleshooting

```bash
# Update yt-dlp (important!)
brew upgrade yt-dlp

# Check dependencies
yt-dlp --version
fzf --version
jq --version
mpv --version

# Reinstall ytplay
cd ytplay-youtube-terminal
./install.sh
```

### Common issues

**"ytplay: command not found"**
```bash
# Check PATH
echo $PATH | grep ".local/bin"

# Add to PATH if missing
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

**"No results found"**
```bash
# Update yt-dlp (YouTube API changes frequently)
brew upgrade yt-dlp
```

## 🤝 Contributing

Contributions welcome! Please feel free to submit a Pull Request.

## 📄 License

MIT License - see [LICENSE](LICENSE) file for details

## 🙏 Credits

Built with:
- [yt-dlp](https://github.com/yt-dlp/yt-dlp) - YouTube extractor
- [fzf](https://github.com/junegunn/fzf) - Fuzzy finder
- [mpv](https://mpv.io) - Media player
- [jq](https://stedolan.github.io/jq/) - JSON processor

## ⭐ Star History

If this project helped you, please consider giving it a star ⭐

---

**Made with ❤️ for the terminal**

*Enjoy your terminal-based YouTube experience!*
