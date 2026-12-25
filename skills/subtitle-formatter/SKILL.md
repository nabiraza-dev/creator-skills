---
name: subtitle-formatter
description: Format subtitles/captions for 9:16 short-form video — word-by-word, sentence, or hook-only styles with timing and safe-zone rules. Use when the user asks for subtitles, captions timing, SRT, or on-screen text layout for a reel or clip.
---

# Subtitle Formatter

Most viewers watch muted. Subtitles are not accessibility garnish — they are the retention engine.

## Styles

- **Word-by-word (karaoke):** one word highlighted at a time, 3–5 words visible. Best for fast, energetic clips.
- **Sentence:** full line appears with speech. Best for storytelling and debate clips.
- **Hook-only:** no dialogue subtitles; one persistent hook line at top. Best for visual/wholesome moments.

## Timing rules

- Subtitle appears ≤0.1s before the word is spoken, never after.
- Minimum display 0.4s per chunk; merge short words ("of the", "I was").
- Break lines at natural breath points, max 2 lines, max ~22 characters per line at 9:16.
- Highlight the emotional keyword in a contrasting colour (yellow/green), one per chunk.

## Layout (1080×1920)

- Hook text: top safe zone, y ≈ 120–260px, bold, stroke/shadow for contrast.
- Subtitles: lower third, y ≈ 1250–1450px — above the platform caption/UI zone.
- Watermark: small, bottom corner above UI, semi-transparent.
- Font: heavy sans (Montserrat ExtraBold / Anton class), all-caps only for hooks, sentence case for dialogue.

## Output

When asked for a file, produce valid SRT or ASS with the rules above. When asked for a spec, give style, font, size, colours, position, and chunking — ready to paste into CapCut/Premiere/ffmpeg.
