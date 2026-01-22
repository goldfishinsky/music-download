# Usage Examples

This document shows various ways to use the music-download skill with Claude Code.

## Basic Usage

### Single Track Download

```
User: Download sad piano music
Claude: [Searches YouTube and downloads 1 sad piano track to Downloads folder]
```

### Multiple Tracks

```
User: Get me 5 lofi hip hop tracks
Claude: [Downloads up to 5 lofi hip hop tracks]
```

## Multi-Language Support

### Chinese

```
User: 下载悲伤安静的背景音乐
Claude: [Downloads sad, quiet background music]
```

### Japanese

```
User: リラックスできる音楽をダウンロード
Claude: [Downloads relaxing music]
```

### Spanish

```
User: Descarga música épica de orquesta
Claude: [Downloads epic orchestral music]
```

## Specific Use Cases

### Background Music for Videos

```
User: I need background music for my YouTube video. Download 3 upbeat acoustic tracks.
Claude: [Downloads 3 upbeat acoustic music tracks]
```

### Study/Focus Music

```
User: Find me some focus music, instrumental only
Claude: [Downloads instrumental focus music]
```

### Workout Playlist

```
User: Download 5 high-energy workout songs
Claude: [Downloads up to 5 high-energy tracks]
```

### Relaxation/Meditation

```
User: Get me calming nature sounds with soft music
Claude: [Downloads calming nature music]
```

## Genre-Specific Requests

```
User: Download jazz piano
User: Get me some classical violin music
User: Find electronic ambient music
User: Download acoustic guitar instrumentals
User: Get me 80s synthwave music
```

## Mood-Based Requests

```
User: Download happy uplifting music
User: Get me something melancholic
User: Find energetic music for coding
User: Download peaceful morning music
```

## Technical Scenarios

### When ffmpeg is not available

```
Output: ⚠️ ffmpeg not found - downloading as m4a/webm instead of mp3
[Downloads proceed in original audio format]
```

### Download Location

Files are saved to `~/Downloads` by default with names like:
```
Sad Piano Music - Relaxing Music.mp3
Lofi Hip Hop Beats to Study To.mp3
Epic Orchestral Music - Cinematic Trailer.mp3
```

### Handling Duplicate Names

If a file with the same name exists:
```
Sad Piano Music - Relaxing Music.mp3
Sad Piano Music - Relaxing Music_(1).mp3
Sad Piano Music - Relaxing Music_(2).mp3
```

## Error Scenarios

### No Results Found

```
User: Download asdfghjklqwerty12345
Claude: ❌ No videos found for this query
```

### Network Issues

```
Claude: ❌ Failed to download: Network error
[Continues with other tracks if downloading multiple]
```

## Tips for Best Results

1. **Be Specific**: "sad piano music" works better than just "music"
2. **Use Descriptive Terms**: "upbeat", "calm", "epic", "acoustic"
3. **Include Genre**: "jazz", "classical", "electronic", "rock"
4. **Add Context**: "for studying", "for workout", "for video background"
5. **Reasonable Count**: Request 1-5 tracks for best results

## Advanced Usage

### Custom Download Path

Set environment variable before running:
```bash
export DOWNLOADS_PATH="/path/to/custom/folder"
```

### Programmatic Usage

You can also run the skill directly:
```bash
PARAM_QUERY="lofi hip hop" PARAM_COUNT=3 node index.js
```
