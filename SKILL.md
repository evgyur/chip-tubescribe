---
name: chip-tubescribe
description: YouTube video summarization with DOCX/MP3 export. Integrates /summ command for structured Russian-language summaries.
metadata:
  clawdbot:
    emoji: 🎬
    command: /summ
---

# chip-tubescribe — YouTube Summary Skill

Summarizes YouTube videos into structured Russian-language summaries with optional audio (MP3) export.

## Commands

- `/summ <YouTube-URL>` — Create structured summary of video
- `/summ --audio <YouTube-URL>` — Summary + MP3 audio via Kokoro TTS

## What it does

1. Downloads video metadata and transcript via `summarize` CLI or yt-dlp fallback
2. Cleans transcript (timestamps, speaker labels)
3. Generates structured Russian summary with:
   - Executive summary (2-3 sentences)
   - Key sections with timestamps
   - Top 3 actionable insights
   - Conclusion with unique takeaways
4. Exports to DOCX (via pandoc) and optionally MP3 (via Kokoro TTS)

## Requirements

- `summarize` CLI (npm: @steipete/summarize)
- `pandoc` (apt)
- `yt-dlp` (pip or apt)
- `kokoro` TTS (optional, for audio)

## Quick start

```bash
# Install dependencies
npm install -g @steipete/summarize
apt install pandoc yt-dlp

# Run summary
python3 /opt/clawd-workspace/skills/secret/tubescribe/scripts/tubescribe.py "https://www.youtube.com/watch?v=..."
```

## Output artifacts

- `{id}_source.json` — Raw metadata + transcript
- `{id}_output.md` — Markdown summary
- `{id}_output.docx` — Word document
- `{id}_audio.mp3` — Audio summary (if --generate-audio)

## Configuration

Edit `~/.tubescribe/config.json`:

```json
{
  "document": "DOCX",
  "audio": "MP3"
}
```

## References

- Original skill: `../tubescribe/`
- Summarize CLI: https://github.com/steipete/summarize
