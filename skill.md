---
name: music-download
description: Analyze user's music request and download from YouTube using optimized search keywords
version: 2.0.0
runtime: prompt
---

# Music Download Skill

This skill helps users download music from YouTube by first analyzing their request and generating optimized search keywords.

## Decision Flow

```
User Request
    ↓
Is it a specific song/artist?
    ↓                      ↓
   YES                    NO
    ↓                      ↓
Precise Search        Fuzzy Search
    ↓                      ↓
Download 1 track      Generate 2-3 keywords
                           ↓
                      Download 2 tracks per keyword
                           ↓
                      Total: 4-6 tracks
```

## Workflow

**IMPORTANT: You MUST follow these steps in order:**

### Step 1: Analyze Request Type

First, determine if this is a **precise** or **fuzzy** search:

**Precise Search** (直接下载):
- User provides specific song name, artist, or exact title
- Examples: "Download Shape of You by Ed Sheeran", "下载周杰伦的稻香", "Get me Bohemian Rhapsody"
- Action: Download directly using user's exact query

**Fuzzy Search** (关键词推理):
- User describes mood, genre, or vague requirements
- Examples: "リラックスできる音楽", "悲伤安静的背景音乐", "epic battle music"
- Action: Generate 2-3 optimized keywords and download multiple tracks per keyword

### Step 2A: Precise Search Path

If user gave specific song/artist:
1. Acknowledge the specific request
2. Execute download directly:
```bash
cd /Users/henry/Documents/code/llm-skills/src/skills/music-download
PARAM_QUERY="[exact user query]" PARAM_COUNT=1 node index.js
```
3. Verify and report

### Step 2B: Fuzzy Search Path

If user gave mood/genre description:

**2B.1 - Analyze Intent:**
- What genre/mood are they looking for?
- What language did they use?
- Are there specific characteristics mentioned (instrumental, vocal, tempo, etc.)?

**2B.2 - Generate 2-3 Optimized Keywords:**

Create English keywords that will yield better YouTube results:

**Examples:**
- "リラックスできる音楽" (relaxing music) →
  - "relaxing piano music ambient"
  - "calm meditation music 1 hour"
  - "peaceful background music for study"

- "悲伤安静的背景音乐" (sad quiet BGM) →
  - "sad piano music emotional"
  - "melancholic ambient background music"
  - "quiet sad instrumental"

- "史诗般的战斗音乐" (epic battle music) →
  - "epic orchestral battle music"
  - "powerful cinematic action music"
  - "dramatic fight scene soundtrack"

**Why English keywords work better:**
- More content available on YouTube
- Better search algorithm results
- Higher quality professionally produced tracks
- More specific genre categorization

**2B.3 - Present Analysis:**

Show your keywords to the user:
```
I analyzed your request for [describe what they want].

I'll download 2 tracks for each of these optimized keywords:

1. "[keyword 1]" - [why this works]
2. "[keyword 2]" - [why this works]
3. "[keyword 3]" - [why this works]

This will give you 6 tracks total with good variety.
```

**2B.4 - Batch Download:**

Execute downloads for each keyword with PARAM_COUNT=2:

```bash
cd /Users/henry/Documents/code/llm-skills/src/skills/music-download

# Keyword 1
PARAM_QUERY="[keyword 1]" PARAM_COUNT=2 node index.js

# Keyword 2
PARAM_QUERY="[keyword 2]" PARAM_COUNT=2 node index.js

# Keyword 3
PARAM_QUERY="[keyword 3]" PARAM_COUNT=2 node index.js
```

**Important Notes:**
- The ytsr library may show warnings about parsing YouTube UI elements - these can be ignored
- Each download typically takes 30-60 seconds depending on video length
- Files are saved to ~/Downloads folder
- Maximum 2 tracks per keyword to avoid overwhelming the user

### Step 3: Verify and Report

After all downloads complete:
- Count how many files were successfully downloaded
- List the filenames
- Show total size if relevant
- Mention the download location

## Requirements

**System Dependencies (must be installed):**
- `yt-dlp` - for downloading from YouTube
- `ffmpeg` - for converting to MP3 format

**Node Dependencies (auto-installed):**
- ytsr
- glob

## Usage Examples

**Example 1 - Precise Search (Exact Song):**
```
User: "Download Shape of You by Ed Sheeran"
You: [Analyze] → Precise search, specific song and artist
     [Execute] → Direct download: PARAM_QUERY="Shape of You Ed Sheeran" PARAM_COUNT=1
     [Report] → Downloaded 1 file
```

**Example 2 - Fuzzy Search (Mood/Genre):**
```
User: "リラックスできる音楽をダウンロード"
You: [Analyze] → Fuzzy search, wants relaxing/calming music
     [Generate] →
       - "relaxing piano ambient music"
       - "calm meditation music sleep"
       - "peaceful nature sounds music"
     [Present] → Show keywords and explain downloading 2 tracks each (6 total)
     [Execute] → Batch download all 3 keywords with PARAM_COUNT=2
     [Report] → Downloaded 6 files total
```

**Example 3 - Fuzzy Search (Genre Description):**
```
User: "Download some lofi beats"
You: [Analyze] → Fuzzy search, lofi genre but not specific
     [Generate] →
       - "lofi hip hop beats to study"
       - "chill lofi jazz instrumental"
       - "relaxing lofi music 24/7"
     [Execute] → Batch download with 2 tracks per keyword
     [Report] → Downloaded 6 files total
```

**Example 4 - Precise Search (Chinese Song):**
```
User: "下载周杰伦的晴天"
You: [Analyze] → Precise search, specific artist and song name
     [Execute] → Direct download: PARAM_QUERY="周杰伦 晴天" PARAM_COUNT=1
     [Report] → Downloaded 1 file
```

## Error Handling

- If yt-dlp is not found, instruct user to install it
- If search returns no results, suggest alternative keywords
- If download fails, check network and try again or suggest different search terms
