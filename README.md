# Music Download Skill for Claude Code

A Claude Code skill that enables downloading music from YouTube using natural language queries. Search and download audio tracks in MP3 format directly through conversation.

## Features

- 🔍 Natural language search queries (supports any language)
- 🎵 High-quality audio downloads
- 🎼 Automatic MP3 conversion (with ffmpeg)
- 📁 Clean filename sanitization
- 🌍 Multi-language support
- ⚡ Batch downloads (up to 5 tracks)

## Prerequisites

### System Requirements

1. **yt-dlp** (required)
   ```bash
   # macOS
   brew install yt-dlp

   # Linux
   sudo apt install yt-dlp
   # or
   pip install yt-dlp

   # Windows
   winget install yt-dlp
   ```

2. **ffmpeg** (optional, for MP3 conversion)
   ```bash
   # macOS
   brew install ffmpeg

   # Linux
   sudo apt install ffmpeg

   # Windows
   winget install ffmpeg
   ```

### Claude Code

Make sure you have [Claude Code](https://github.com/anthropics/claude-code) installed.

## Installation

1. Clone or download this skill to your Claude Code skills directory:
   ```bash
   cd ~/.claude/skills
   git clone <this-repo-url> music-download
   ```

2. Install Node.js dependencies:
   ```bash
   cd music-download
   npm install
   ```

3. Restart Claude Code or reload skills.

## Usage

Simply ask Claude to download music in natural language:

```
"Download some chill lofi music"
"Get me sad piano background music"
"Download 3 epic orchestral tracks"
"下载悲伤的背景音乐"
```

Claude will automatically:
1. Search YouTube for matching videos
2. Download the audio
3. Convert to MP3 (if ffmpeg is available)
4. Save to your Downloads folder

## Configuration

### Change Download Location

Edit `index.js` line 14 to customize the download path:
```javascript
const downloadsPath = process.env.DOWNLOADS_PATH || '/your/custom/path';
```

Or set the environment variable:
```bash
export DOWNLOADS_PATH="/your/custom/path"
```

## Examples

| User Request | What Happens |
|--------------|--------------|
| "Download sad piano music" | Downloads 1 sad piano track |
| "Get 5 epic orchestral songs" | Downloads up to 5 orchestral tracks |
| "下载安静的爵士乐" | Downloads 1 quiet jazz track |

## How It Works

1. **Search**: Uses `ytsr` to search YouTube
2. **Download**: Uses `yt-dlp` to download audio
3. **Convert**: Uses `ffmpeg` to convert to MP3 (if available)
4. **Rename**: Sanitizes video title for filename
5. **Save**: Stores in Downloads folder

## Limitations

- Maximum 5 tracks per request (configurable)
- Requires active internet connection
- YouTube rate limiting may apply
- 5-minute timeout per download

## Troubleshooting

### "yt-dlp not found"
Install yt-dlp using one of the methods above, or ensure it's in your PATH.

### "No videos found"
Try a different search query or check your internet connection.

### "ffmpeg not found"
ffmpeg is optional. Without it, downloads will be in m4a/webm format instead of MP3.

### Downloads fail silently
Check that you have write permissions to the Downloads folder.

## Contributing

Contributions welcome! Please feel free to submit a Pull Request.

## License

MIT License - feel free to use and modify as needed.

## Related Projects

- [yt-dlp](https://github.com/yt-dlp/yt-dlp) - Download videos from YouTube
- [Claude Code](https://github.com/anthropics/claude-code) - AI-powered coding assistant
- [ytsr](https://github.com/TimefoAjax/node-ytsr) - YouTube search library

## Author

Created for the Claude Code community.
