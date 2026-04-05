# YouTube Downloader Skill

A Claude Code skill for downloading YouTube videos and audio using yt-dlp.

## Installation

### Option 1: Claude Code Plugin (Recommended)

```bash
/plugin marketplace add <your-github-username>/youtube-downloader-skill
/plugin install youtube-downloader
```

### Option 2: Manual

Copy `SKILL.md` to your Claude Code commands directory:

```bash
# Global (all projects)
cp SKILL.md ~/.claude/commands/youtube-downloader.md

# Project-level
cp SKILL.md .claude/commands/youtube-downloader.md
```

## Usage

Once installed, use it in Claude Code:

```
/youtube-downloader https://youtu.be/dQw4w9WgXcQ
```

Or simply tell Claude: "Download this YouTube video: <URL>"

## Features

- Single video download (best quality)
- Playlist download with organized output
- Audio-only extraction (MP3)
- Resolution control
- Cookie-based authentication for restricted content
- Post-download file info reporting

## Prerequisites

- [yt-dlp](https://github.com/yt-dlp/yt-dlp)
- [ffmpeg](https://ffmpeg.org/)

## License

MIT
