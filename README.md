# Creator Skills 🎬

**Agent skills for short-form creators** — a free, open-source skill pack that teaches AI coding agents (Claude Code, Codex, Cursor, and any agent that reads `SKILL.md`) how to do the work behind viral Reels, Shorts, and TikToks.

Most agent-skill repos are built for programmers. This one is built for the people actually feeding the algorithm: clip pages, streamers, editors, and faceless-channel creators — including Hinglish (Hindi + English) creators, who are almost completely ignored by existing tools.

## Skills in this pack

| Skill | What it does |
|---|---|
| [viral-hook-writer](skills/viral-hook-writer/SKILL.md) | Scroll-stopping first-3-seconds hooks with a CAPS keyword + emoji |
| [caption-and-seo](skills/caption-and-seo/SKILL.md) | Long SEO captions, keyword lines, and hashtag sets |
| [subtitle-formatter](skills/subtitle-formatter/SKILL.md) | Word-by-word / sentence / hook-only subtitles, timing and 9:16 safe zones |
| [clip-moment-finder](skills/clip-moment-finder/SKILL.md) | Best 8–20s moments in a stream/VOD: wholesome, chemistry, funny-fail, shock |
| [thumbnail-and-cover-text](skills/thumbnail-and-cover-text/SKILL.md) | Cover-frame selection + 2–5 word cover text |
| [reel-audit](skills/reel-audit/SKILL.md) | Audit a reel/page: hook, retention, caption, bio, upload pattern |
| [short-script-writer](skills/short-script-writer/SKILL.md) | 30–120s scripts with hook, open loops, payoff |
| [hinglish-creator-copy](skills/hinglish-creator-copy/SKILL.md) | Natural Roman-Hindi/Hinglish copy that doesn't sound translated |

## Install

```bash
# Claude Code
cp -r skills/* ~/.claude/skills/
# Codex
cp -r skills/* ~/.codex/skills/
```

Then ask your agent in plain language — "write 5 hooks for this clip", "audit this reel" — and the matching skill loads automatically.

## Why this exists

Short-form video is the biggest content market on earth, and creators are adopting AI agents fast — but the skills ecosystem is almost entirely developer tooling. Creator Skills brings proven clip-page patterns (moment selection beats format; the hook is the thumbnail; retention is engineered, not luck) into reusable, inspectable markdown any agent can run.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Real examples from real pages (with view counts) are gold.

## License

[MIT](LICENSE) — free for personal and commercial use.
