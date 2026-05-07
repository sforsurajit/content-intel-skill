# Content Intel — Claude Code Skill

A Claude Code skill that turns any URL into verified, research-backed Instagram content — written in a 30-year expert copywriter voice.

Drop a YouTube video, Instagram post, Facebook link, or news article URL. The skill fact-checks every claim against Reuters, AP, BBC, Snopes, and PolitiFact, does additional research to find angles the original missed, then writes a complete script and outputs it as an Image post brief, Carousel slides, or Remotion-ready Video JSON.

---

## What it does

**Step 1 — Extract**
Pulls content from YouTube, Instagram, Facebook, or any article URL. Uses `yt-dlp` + `ffmpeg` for video (transcript + frame analysis), WebFetch for articles.

**Step 2 — Fact-check every claim**
Identifies 3–7 specific verifiable claims and runs each one through free sources:
- Reuters, AP, BBC, NYT for news verification
- Snopes, PolitiFact, FactCheck.org for debunking
- Age-checks the story to flag recycled/outdated content

Each claim gets a verdict: `VERIFIED` / `MISLEADING` / `OUTDATED` / `UNVERIFIED` / `FALSE`

**Step 3 — Deep research**
Finds statistics, expert quotes, and context beyond what the original source covered — specifically to surface angles most people miss.

**Step 4 — Write the script**
Presents 3 hook options (Emotional / Data-Contrarian / Urgency), then writes the full script after you pick one. Zero fluff, zero hedging, every sentence earns its place.

**Step 5 — Format output**
Choose your format:
- **Image post** — visual brief + caption + hashtags
- **Carousel** — up to 10 slides, one point each, structured for maximum saves
- **Video script** — Remotion-ready JSON with scenes, voiceover, and visual direction

---

## Output example

```
VERIFICATION REPORT
Claim 1: "75% of Google searches end without a click" → VERIFIED — SparkToro (2024), confirmed by SimilarWeb
Claim 2: "AEO replaced SEO in 2023" → FALSE — SEO still primary; AEO is additive
Age check: Story originally from 2021, resurfaced without update — OUTDATED context
Overall verdict: MISLEADING

RESEARCH SUMMARY
5-7 key findings beyond the original source...

HOOK OPTIONS (pick A, B, or C)
A) Emotional: ...
B) Data/Contrarian: ...
C) Urgency: ...

SCRIPT → CAROUSEL → EXTRAS
```

---

## Installation

```bash
git clone https://github.com/sforsurajit/content-intel
cp -r content-intel/content-intel ~/.claude/skills/
```

On Windows (PowerShell):
```powershell
git clone https://github.com/sforsurajit/content-intel
xcopy /E /I content-intel\content-intel "$env:USERPROFILE\.claude\skills\content-intel"
```

---

## Usage

```
/content-intel [url]
/content-intel [url] [target audience, brand voice]
```

Examples:
- `/content-intel https://youtu.be/abc123`
- `/content-intel https://www.reuters.com/article/xyz fitness audience, motivational tone`
- `/content-intel https://www.instagram.com/p/abc123`

---

## Requirements

- [Claude Code](https://claude.ai/code)
- `yt-dlp` — for video extraction (`pip install yt-dlp`)
- `ffmpeg` — for frame extraction (optional, enhances video analysis)
- Without these, the skill falls back to WebFetch for video URLs

---

## What's in this repo

```
content-intel/       ← the Claude Code skill (install this)
  SKILL.md
dist/
  codex/             ← OpenAI Codex-compatible version
evals/
  evals.json         ← evaluation test cases
```

---

## License

MIT
