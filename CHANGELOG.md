# Changelog

All notable changes to **ytplay** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [3.1.0] - 2026-11-28

### Added
- **Video in the preview pane** - `Space` plays the selected video where the thumbnail was; the list stays usable and the video keeps playing while you browse; `Space` again pauses and resumes
- **Full screen toggle** - `t` switches the playing video to full screen and back without reloading the stream; `Space`, arrows, `n` / `p` work in full screen; true-color blocks when the terminal has no Kitty graphics
- **Loading phases** - The preview's top border and the pane show `Resolving…`, `YouTube wait: Ns left`, `Opening stream…` and `Buffering N%` instead of a bare `Loading…`
- **Failure messages** - Unavailable, age-restricted, blocked or network failures are named in the preview's top border
- **Sort by date** - Results are shown newest first by default; `o` switches the current results to relevance and back, without a new search; the list has an age column (`3d`, `5mo`, `4y`). Dates are YouTube's approximate ones and live streams have none
- **Environment variables** - `YTPLAY_VIDEO_HEIGHT`, `YTPLAY_VIDEO_FPS`, `YTPLAY_FAST_START` (HLS-first start that skips YouTube's wait), `YTPLAY_VIDEO_ID`

### Changed
- The playback status (state, position, queue, title, messages) moved from the footer to the preview's top border; the footer is now only the shortcuts, with coloured keys and symbols (`⏎` `␣` `⇥` `⎋`)
- One mpv plays audio, pane video and full screen; switching between them keeps the stream and the position
- The stream is capped at 1080p and 30 fps instead of 720p, preferring VP9 or AVC over low-bitrate AV1, which made full-screen video look pixelated
- `Enter` on the playing row hides the picture and keeps the audio, without reloading
- `v` opens the window at the current position of the playing video
- `x` stops playback and brings the thumbnail back
- The preview pane follows terminal resizes while a video plays in it

### Removed
- `h` (terminal HD video): `t` now chooses Kitty graphics or true-color blocks automatically
- `YTPLAY_HD_SCALE`

---

## [3.0.0] - 2026-11-28

### Added
- **Persistent TUI** - Search again, filter and change the period without quitting
- **Background audio** - mpv runs behind the list; pause, seek, next/previous, stop and queue from the keyboard
- **Now-playing footer** - Title, position and queue position, with the main shortcuts; adapts to the terminal width
- **Preview pane** - Thumbnail (Kitty graphics), channel, duration, views and description; thumbnails are prefetched after each search
- **Terminal HD video** - Real pixels through the Kitty graphics protocol (`mpv --vo=kitty`, shared-memory frames), sized with `YTPLAY_HD_SCALE`
- **Single-key shortcuts** - Navigation mode where letters are commands; `s` and `/` open a text prompt; `?` shows the help
- **Environment variables** - `YTPLAY_HD_SCALE`, `YTPLAY_THUMBS`, `YTPLAY_MPV_OPTS`

### Changed
- Period filters (`--today`, `--week`, `--month`, `--year`) use YouTube's own upload-date filter and can be placed anywhere on the command line; `f` cycles them inside the app
- Terminal video modes cap the stream at 720p
- The timed "choose a mode" question is gone: `Enter` plays audio, `v` / `t` / `h` play video
- `install.sh` works through `curl | bash` and picks `~/.bash_profile` or `~/.zshrc` from the login shell
- fzf 0.63 or newer is now required

### Fixed
- Search no longer fails with recent yt-dlp versions, which removed `ytsearchdate`
- Titles containing `|` no longer break the columns
- Clear messages on bad arguments, empty results or a failing yt-dlp

---

## [2.4.0] - 2025-10-07

### Added
- **Terminal video mode** - True-color rendering inside the terminal (`mpv --vo=tct`)

---

## [2.3.0] - 2025-10-07

### Added
- **Temporal filters** - `--today`, `--week`, `--month`, `--year`

### Changed
- Unicode icons and a single color palette for the fzf interface

---

## [2.1.0] - 2025-10-06

### 🎨 Added
- **ASCII Logo** - Beautiful branded startup screen displaying "ytplay" ASCII art
- **Formatted columns display** - Results now show in clean table format:
  - Title (60 chars max)
  - Duration (human-readable: "15min", "1h23m")
  - View count (abbreviated: "1.5M", "234K")
  - Upload date (formatted: "Jan'24", "Feb'23")
  - Author name (20 chars max)
- **Playlist position counter** in mpv - Real-time display of current position `[2/5]`
- **Enhanced status messages** in mpv with emoji indicators (▶️, ♪, ⏱)

### ✨ Improved
- **fzf interface modernization**:
  - Rounded borders (`--border=rounded`)
  - Styled header with column names
  - Better visual hierarchy with emoji prompts
- **Date formatting** - Converts YYYYMMDD to human-readable "MMM'YY" format
- **Duration formatting** - Converts seconds to "Xmin" or "XhYYm" format
- **View count abbreviation** - Large numbers shown as "X.XM" or "XK"

### 🐛 Fixed
- Case statement syntax errors causing script crashes
- Space handling in metadata parsing
- Video ID extraction from formatted strings

### 📝 Documentation
- Updated README.md with v2.1 features
- Added version badge linking to CHANGELOG
- Created comprehensive CHANGELOG

---

## [2.0.0] - 2025-01-05

### 🎉 Initial Release
- Interactive YouTube search via yt-dlp
- Fuzzy finder selection with fzf
- Multi-selection support (Tab key)
- Playlist creation and navigation
- Audio-first streaming with mpv
- Optional video playback mode
- Keyboard shortcuts for playlist navigation (`<` `>`)
- Complete installation script
- Comprehensive documentation suite

### 📚 Documentation
- Quick Start Guide
- Complete User Guide
- mpv Keyboard Shortcuts Reference
- Installation Guide
- Troubleshooting Section

---

## Roadmap

### Planned for v2.2
- [ ] Configuration file support (~/.config/ytplay/config)
- [ ] History/favorites management
- [ ] Download queue for offline playback
- [ ] Custom format presets (audio quality, video quality)

### Future Considerations
- [ ] Playlist export/import (M3U, JSON)
- [ ] Integration with external music services
- [ ] Thumbnail preview in terminal (if supported)
- [ ] Search filters (duration, upload date, channel)

---

**Legend:**
- 🎉 Major release
- ✨ Enhancement
- 🎨 UI/UX improvement
- 🐛 Bug fix
- 📝 Documentation
- 🔧 Configuration
- ⚡ Performance

[2.1.0]: https://github.com/iamthemediagit/ytplay-youtube-terminal/releases/tag/v2.1.0
[2.0.0]: https://github.com/iamthemediagit/ytplay-youtube-terminal/releases/tag/v2.0.0
