---
name: youtube-downloader
description: Download YouTube videos and audio using yt-dlp. Use this skill whenever the user wants to download, save, rip, extract, or grab videos or audio from YouTube. Triggers on phrases like "download YouTube video", "save this video", "extract audio from YouTube", "download playlist", "rip YouTube music", or when the user provides a YouTube URL (youtu.be, youtube.com/watch, youtube.com/playlist). Also handles age-restricted or member-only content via cookies.
---

# YouTube Downloader

A robust, self-contained workflow for downloading YouTube media with yt-dlp.

## Step 1: Environment Check

Run these checks **every time** before downloading. If any tool is missing, ask the user to install it before proceeding.

```bash
yt-dlp --version
ffmpeg -version 2>&1 | head -1 || ffmpeg -version 2>&1 | findstr "ffmpeg"
node --version
```

**Required tools:**
| Tool | Purpose | Install |
|------|---------|---------|
| yt-dlp | Download engine | Windows: `winget install yt-dlp` / Cross-platform: `pip install yt-dlp` |
| ffmpeg | Merge video+audio, convert formats | Windows: `winget install Gyan.FFmpeg` / Linux: `sudo apt install ffmpeg` / Mac: `brew install ffmpeg` |
| Node.js | Solve YouTube JS challenges (prevents download failures) | https://nodejs.org |

## Step 2: Determine Output Directory

Ask the user where to save files, or use a sensible default:

- If the user specified a path, use it
- Otherwise, create and use `~/Downloads/YouTube/` (or the platform equivalent)

```bash
mkdir -p "<OUTPUT_DIR>"
```

**All download commands below include `-o` inline — do NOT rely on a config file being present.**

## Step 3: Cookies Check (Important)

Many YouTube videos (age-restricted, member-only, live streams) require browser cookies. Before downloading, check if cookies are available:

1. If a yt-dlp config file exists (`%APPDATA%/yt-dlp/config` on Windows, `~/.config/yt-dlp/config` on Linux/Mac) and references a cookies file, use it
2. If no config or cookies found, proceed without cookies (works for most public videos)
3. If download fails with "Sign in to confirm" error, ask user to export cookies (see Troubleshooting)

When cookies are needed, add this flag to any command:
```bash
--cookies "/path/to/cookies.txt"
```

## Step 4: Download

Select the appropriate workflow based on what the user asked for.

### A. Single Video — Best Quality (Default)

```bash
yt-dlp -f "bestvideo+bestaudio" --merge-output-format mp4 -o "<OUTPUT_DIR>/%(title)s.%(ext)s" "<URL>"
```

### B. Single Video — Max Resolution

```bash
yt-dlp -f "bestvideo[height<=?HEIGHT]+bestaudio" --merge-output-format mp4 -o "<OUTPUT_DIR>/%(title)s.%(ext)s" "<URL>"
```

Replace `HEIGHT` with: `360`, `480`, `720`, `1080`, `1440`, `2160`

### C. Audio Only (MP3)

```bash
yt-dlp -x --audio-format mp3 --audio-quality 0 -o "<OUTPUT_DIR>/%(title)s.%(ext)s" "<URL>"
```

`--audio-quality 0` = best quality (320kbps for MP3).

### D. Audio Only (Other formats)

```bash
yt-dlp -x --audio-format <FORMAT> -o "<OUTPUT_DIR>/%(title)s.%(ext)s" "<URL>"
```

Supported formats: `mp3`, `flac`, `wav`, `m4a`, `opus`, `vorbis`.

### E. Playlist

```bash
yt-dlp -f "bestvideo+bestaudio" --merge-output-format mp4 -o "<OUTPUT_DIR>/%(playlist_title)s/%(playlist_index)03d - %(title)s.%(ext)s" "<PLAYLIST_URL>"
```

This creates a subfolder named after the playlist.

### F. Playlist — Audio Only

```bash
yt-dlp -x --audio-format mp3 --audio-quality 0 -o "<OUTPUT_DIR>/%(playlist_title)s/%(playlist_index)03d - %(title)s.%(ext)s" "<PLAYLIST_URL>"
```

### Large File / Unstable Network

For large files or unreliable connections, add these flags for resilience:

```bash
--retries 10 --fragment-retries 10 --continue --throttled-rate 100K
```

- `--continue`: Resume interrupted downloads
- `--retries` / `--fragment-retries`: Retry on failures
- `--throttled-rate`: Abort and retry if YouTube throttles the speed

### Combine All Options Example

```bash
yt-dlp -f "bestvideo+bestaudio" --merge-output-format mp4 \
  --retries 10 --fragment-retries 10 --continue --throttled-rate 100K \
  -o "<OUTPUT_DIR>/%(title)s.%(ext)s" \
  "<URL>"
```

## Step 5: Report Results

After download completes, report to the user:

```bash
# Get file info
ls -lh "<OUTPUT_DIR>/" 2>/dev/null || dir "<OUTPUT_DIR>\"
```

Report:
1. **File location**: Full path to the saved file
2. **File size**: In MiB or GiB
3. **Duration**: If ffprobe is available, run `ffprobe -v quiet -show_entries format=duration -of csv=p=0 "<FILE>"` and convert to minutes

## Troubleshooting

### Cookie Export Guide

If you see `ERROR: Sign in to confirm your age` or similar auth errors:

1. Install a browser extension: "Get cookies.txt LOCALLY" (recommended, processes locally without sending data to servers)
2. Open YouTube in that browser (make sure you're logged in)
3. Export cookies for youtube.com and save as `cookies.txt`
4. Add `--cookies "/path/to/cookies.txt"` to your download command

### Common Errors

| Error | Cause | Solution |
|-------|-------|----------|
| `Sign in to confirm` | Cookies missing or expired | Export fresh cookies from browser, use `--cookies` flag |
| `Requested format not available` | Format string doesn't match available streams | Run `yt-dlp -F "<URL>"` to list formats, adjust `-f` selector |
| `FFmpegPostProcessorError: Conversion failed` | VP9 codec merge issue | Force MP4 sources: `-f "bestvideo[ext=mp4]+bestaudio[ext=m4a]/best"` |
| `Unable to download webpage` | Network or region issue | Try adding `--geo-bypass`; check VPN/proxy settings |
| `n challenge solving failed` | Node.js not found | Install Node.js or add `--js-runtimes "node:/path/to/node"` |
| `HTTP Error 429: Too Many Requests` | Rate limited | Wait a few minutes, add `--sleep-requests 1` to slow down |

### yt-dlp Configuration File (Optional)

For frequent use, create a config file to avoid repeating common flags:

- **Windows**: `%APPDATA%/yt-dlp/config`
- **Linux/macOS**: `~/.config/yt-dlp/config`

Example:
```
--cookies /path/to/cookies.txt
-o ~/Downloads/YouTube/%(title)s.%(ext)s
--merge-output-format mp4
```

When a config file exists, the commands in this skill still work — any flags you pass on the command line override config file values.
