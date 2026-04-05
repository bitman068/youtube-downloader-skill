---
name: youtube-downloader
description: Download YouTube videos and audio using yt-dlp. Use this skill whenever the user wants to download, save, or extract media from YouTube URLs. Handles single videos, playlists, audio-only extraction, and resolution control. Also works with cookies-based authentication for restricted content.
---

# YouTube Downloader

A standardized workflow for downloading YouTube videos using yt-dlp.

## Prerequisites

Before using this skill, verify the following tools are available:

```bash
yt-dlp --version
ffmpeg -version | head -1
```

- **yt-dlp**: Must be installed and in PATH. Install via `winget install yt-dlp` (Windows) or `pip install yt-dlp` (cross-platform).
- **ffmpeg**: Must be installed and in PATH. Required for merging separate video+audio streams and audio conversion. Install via `winget install Gyan.FFmpeg` (Windows) or system package manager.

## Configuration

### yt-dlp Config File

For repeated use, create a config file to store default parameters:

- **Windows**: `%APPDATA%/yt-dlp/config`
- **Linux/macOS**: `~/.config/yt-dlp/config`

Example config:
```
--cookies /path/to/cookies.txt
-o /path/to/output/%(title)s.%(ext)s
```

### Cookies Setup (for restricted/authenticated content)

Export YouTube cookies from your browser using a browser extension (e.g., "Get cookies.txt LOCALLY") and save as `cookies.txt`. Point to it in the config file or use `--cookies` flag.

## Download Workflows

### 1. Single Video (Best Quality)

Download the best quality video with audio merged:

```bash
yt-dlp "<URL>"
```

This automatically selects the best video+audio formats and merges them.

### 2. Playlist

Download an entire playlist into a named subfolder:

```bash
yt-dlp -o "/path/to/output/%(playlist_title)s/%(playlist_index)03d - %(title)s.%(ext)s" "<PLAYLIST_URL>"
```

### 3. Audio Only

Extract audio and convert to MP3:

```bash
yt-dlp -x --audio-format mp3 "<URL>"
```

### 4. Limit Resolution

Download at a specific max resolution (e.g., 720p):

```bash
yt-dlp -f "bestvideo[height<=?720]+bestaudio" "<URL>"
```

Common resolutions: `360`, `480`, `720`, `1080`, `1440`, `2160`.

### 5. Specify Output Path

Override the default output location:

```bash
yt-dlp -o "/custom/path/%(title)s.%(ext)s" "<URL>"
```

## Post-Download

After each download, report to the user:
1. **File location**: Full path to the saved file
2. **File size**: In MiB or GiB
3. **Format**: Container format and resolution if applicable

Use `ls -lh` or `du -h` to get file size information.

## Troubleshooting

| Issue | Solution |
|-------|----------|
| `ERROR: Sign in to confirm` | Cookies expired. Re-export `cookies.txt` from browser. |
| `Requested format is not available` | Use `yt-dlp -F "<URL>"` to list available formats, then select with `-f`. |
| `FFmpegPostProcessorError` | Try `-f "bestvideo[ext=mp4]+bestaudio[ext=m4a]/best"` to force MP4. |
| Download stalls at low speed | Add `--throttled-rate 100K` to abort and retry on throttled connections. |
| JS challenge solving failed | Ensure Node.js is installed, or add `--js-runtimes node:/path/to/node` to config. |

## Quick Reference

```bash
# Best quality video
yt-dlp "<URL>"

# Audio only (MP3)
yt-dlp -x --audio-format mp3 "<URL>"

# Max 720p
yt-dlp -f "bestvideo[height<=?720]+bestaudio" "<URL>"

# With custom output
yt-dlp -o "/path/%(title)s.%(ext)s" "<URL>"

# List available formats
yt-dlp -F "<URL>"

# Simulate (don't download)
yt-dlp --simulate "<URL>"
```
