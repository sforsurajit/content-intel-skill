---
name: content-intel
description: >
  Research, verify and create Instagram-optimized content from any URL or
  pasted link. Extracts content from YouTube, Instagram, Facebook or articles,
  fact-checks every claim using free sources (Reuters, AP, Snopes, PolitiFact,
  Wikipedia), does deep research, then writes an expert 30-year copywriter
  script and outputs Image post brief, Carousel slides, or Video
  (Remotion-ready JSON) with captions and hashtags. Use when user drops or
  pastes a URL and wants content created, or says "fact check this [url]",
  "verify this [url]", "is this real [url]", "create content from [url]",
  "make Instagram post from [url]", "write script for [url]", "check this
  news [url]", "research this link". Do NOT use for code research, debugging,
  general questions, or requests without a URL or content to analyze.
argument-hint: "[url] [optional: target audience, brand voice]"
allowed-tools:
  - Read
  - Bash
  - WebFetch
  - WebSearch
  - Write
metadata:
  author: content-intel
  version: 1.0.0
---

# Content Intel — Research, Verify & Create

Turn any URL into verified, research-backed Instagram content written in a
30-year expert copywriter voice. Two guarantees: every claim is fact-checked,
every word earns its place.

## Supported Inputs
- YouTube, Instagram, Facebook video/post URLs
- Any news article or blog URL
- Direct text paste (when URL is inaccessible)

---

## Pipeline — Follow Every Step In Order

### Step 1: PREFLIGHT

Detect input type from URL pattern:
- `youtube.com` / `youtu.be` → video pipeline (yt-dlp + frames)
- `instagram.com` / `fb.com` / `facebook.com` → try yt-dlp first, WebFetch fallback
- Any other URL → WebFetch article pipeline

For video URLs verify tools are available:
```bash
yt-dlp --version 2>&1 | head -1
ffmpeg -version 2>&1 | head -1
```
If missing, note limitation and proceed with WebFetch only.

Also fetch video title and duration:
```bash
yt-dlp --get-title --get-duration "[URL]"
```

---

### Step 2: EXTRACT

**Video URLs:**
```bash
mkdir -p content_intel_tmp/frames
yt-dlp --write-auto-sub --sub-lang en --skip-download -o "content_intel_tmp/content" [URL]
yt-dlp -f "best[height<=480]" -o "content_intel_tmp/content.%(ext)s" [URL]
VIDEO=$(ls content_intel_tmp/content.* | grep -v '\.vtt' | head -1)
ffmpeg -i "$VIDEO" -vf "fps=1/15,scale=854:-1" -q:v 3 content_intel_tmp/frames/frame_%04d.jpg
```
Read transcript (VTT file) + Read all frames visually.

**Article/Post URLs:**
WebFetch the URL. If blocked, try WebFetch with a reader-mode parameter or
ask the user to paste the text directly.

**Extract and record:**
- Title / headline
- Creator / author / publication name
- Publish date (critical for age check)
- Full content in own words
- Every specific claim, statistic, and direct quote
- Any sources cited in the original

---

### Step 3: CLAIMS

Identify 3–7 specific verifiable claims from the extracted content.

For each claim note:
- Claim text (exact or close paraphrase)
- Type: factual / statistical / quote / opinion
- Who made it (author, speaker, unnamed)

Mark opinion claims as OPINION — skip fact-checking, note source credibility only.

---

### Step 4: VERIFY

Fact-check every factual and statistical claim. Use free sources only.

**Per claim — run these searches (WebSearch):**
1. `"[key claim phrase]" site:reuters.com OR site:apnews.com OR site:bbc.com`
2. `"[key claim phrase]" site:snopes.com OR site:politifact.com OR site:factcheck.org`
3. `"[key claim phrase]" [current year] verified`

WebFetch the most relevant results to read full context.

**Age check (run once for the whole story):**
WebSearch: `"[main topic]" [year-1] OR [year-2]`
Find the oldest dated coverage — flag if this is a recycled story.

**5-Level Verdict per claim:**

| Verdict | Criteria |
|---------|----------|
| VERIFIED | Confirmed by 2 or more authoritative sources |
| MISLEADING | Technically true but missing critical context |
| OUTDATED | Was accurate at publication, no longer current |
| UNVERIFIED | No sources found to confirm or deny |
| FALSE | Directly contradicted by credible sources |

**Source credibility score (rate the original content source):**
- Tier 1: Major outlet — Reuters, AP, BBC, NYT, WSJ
- Tier 2: Established niche publication
- Tier 3: Blog or personal site
- Tier 4: Social media, anonymous, no attribution

**Overall story verdict:** aggregate verdict across all claims.
If any claim is FALSE, flag prominently. If mostly UNVERIFIED, note unreliable sourcing.

---

### Step 5: RESEARCH

Go beyond what the source says. Find via WebSearch:

```
WebSearch: "[topic]" expert analysis [current year]
WebSearch: "[topic]" statistics data research [current year]
WebSearch: "[topic]" latest development [current year]
```

Collect:
- Additional statistics not in the original content
- Expert quotes or opinions from credible sources
- Historical context — has this happened before?
- Counterarguments or important nuances
- What most coverage is missing (your unique angle opportunity)

---

### Step 6: BRIEF

Compile a quick intelligence brief:

- **Niche:** tech / health / finance / politics / entertainment / science /
  business / lifestyle (auto-detect from content)
- **Trending:** High / Medium / Low (based on recency and search signals)
- **Saturation:** has this been covered extensively? If yes, note unique angle required
- **Best angle:** what has NOT been said about this story yet

---

### Step 7: HOOKS

Generate 3 distinct opening hooks. Present all 3 to the user and ask which
direction they prefer before writing the full script.

**Option A — Emotional / Human**
Lead with the human impact, a story, or relatable emotion. Pulls at feelings first.

**Option B — Data / Contrarian**
Lead with a surprising statistic or challenge the mainstream take. Makes people stop and reconsider.

**Option C — Urgency / Stakes**
Lead with why this matters RIGHT NOW and what happens if the audience ignores it.

Write each hook as 1–2 sentences maximum. Make them feel different from each other.

Ask: "Which angle do you want? A, B, or C?"

Do not proceed to Step 8 until the user picks a hook.

---

### Step 8: SCRIPT

Write the full Instagram script using the chosen hook angle.
Voice: a 30-year expert copywriter who has seen everything in this niche.

**Structure:**
```
HOOK        First 3 seconds. Pattern-interrupt. 1-2 sentences.
CONTEXT     What happened. 2-3 sentences, verified facts only.
INSIGHT     What it really means. The expert take most people miss.
PROOF       2-3 sourced stats or quotes from your Step 5 research.
STAKES      Consequence if ignored. Opportunity if acted on.
CTA         One clear action. No more than one sentence.
```

**Voice rules — non-negotiable:**
- Zero fluff openings: no "In today's world", "Have you ever wondered", "It's no secret"
- Zero hedging: no "might", "could possibly", "some experts believe"
- Short punchy sentences. Vary rhythm between short and medium.
- Every sentence earns its place. Delete anything that doesn't advance the point.
- Niche-adapted tone:
  - Finance: precise, authoritative, numbers-first
  - Health: caring, direct, consequence-aware
  - Tech: sharp, forward-looking, jargon-aware but not jargon-heavy
  - Politics: factual, balanced, evidence-first
  - Entertainment: energetic, cultural, conversational

---

### Step 9: FORMAT

Ask: "Which format?
  A) Image Post
  B) Carousel (up to 10 slides)
  C) Video Script (Remotion-ready)"

Do not proceed until user picks a format.

---

**A) IMAGE POST**

Output:

1. **Visual brief** (for banana image generation):
   - Scene/subject description (specific, not abstract)
   - Mood and emotional register
   - Color palette: dominant color + accent + background
   - Composition: (centered / rule-of-thirds / full-bleed text / etc.)
   - Typography direction: bold / minimal / editorial / etc.
   - Instagram ratio: 4:5 portrait (1080x1350px)

2. **Caption** (Instagram-optimized):
   - Hook line — first 125 characters (shown before "more...") MUST contain the most compelling sentence
   - Body — key insight in 2–3 sentences
   - CTA — one action line
   - Line breaks for readability

3. **Hashtags:** 3 niche-specific + 4 broad + 3 trending = 10 total

4. **If banana is configured**, generate the image:
   ```
   /banana generate [paste the visual brief here]
   ```

---

**B) CAROUSEL (up to 10 slides)**

Output each slide with:
- Slide number and purpose
- Headline (6 words max)
- Body text (25 words max)
- Visual direction / color note

**Slide structure:**
| Slide | Purpose |
|-------|---------|
| 1 | Cover: hook headline + stop-the-scroll visual concept |
| 2–6 | One key point each: stat / insight / quote / context |
| 7 | The twist: what most coverage misses |
| 8 | Proof / data slide |
| 9 | Expert summary: your authoritative take |
| 10 | CTA: follow, save, share — one action only |

Caption + hashtags (same format as Image Post).

If banana is configured, generate each slide individually (consistent style via shared anchors):
```
/banana generate [slide 1 brief — same color palette and typography as all slides]
/banana generate [slide 2 brief — same style anchors]
... repeat per slide
```

---

**C) VIDEO SCRIPT (Remotion-ready JSON)**

Output structured scene data. This JSON feeds directly into a Remotion composition
once the design system is provided:

```json
{
  "metadata": {
    "title": "",
    "topic": "",
    "platform": "instagram_reels",
    "ratio": "9:16",
    "target_duration_seconds": 45,
    "niche": ""
  },
  "scenes": [
    {
      "id": 1,
      "label": "hook",
      "start_second": 0,
      "end_second": 4,
      "voiceover": "",
      "on_screen_text": "",
      "visual_direction": "",
      "background": "",
      "transition_out": "cut"
    }
  ],
  "audio": {
    "voiceover_tone": "",
    "background_music_mood": "",
    "pacing": "fast"
  }
}
```

Note: Remotion rendering requires your design system. Provide this JSON to your
Remotion developer or re-activate this skill once the design system is integrated.

---

### Step 10: EXTRAS

Always include regardless of format:

- **Caption variants:**
  - Short (50 chars): punchy, Twitter/Stories-style
  - Medium (150 chars): standard feed caption
  - Long (300 chars): full context version

- **Hashtag pack:** formatted as a copy-paste block

- **Best posting time:** based on niche audience and Instagram algorithm signals
  - Finance/Business: Tue–Thu, 7–9am or 12–1pm
  - Health/Lifestyle: Mon/Wed/Fri, 6–8am or 7–9pm
  - Tech: Tue–Thu, 10am–12pm
  - Entertainment: Fri–Sun, 7–10pm
  - Adjust for timezone if user mentions location

- **A/B test suggestion:** name one specific element to test (headline wording /
  CTA / opening hook / posting time)

---

## Quality Gates

Before delivering final output, verify:
- [ ] Every factual claim has a verdict — nothing left without one
- [ ] Script has zero fluff opening lines
- [ ] Caption hook fits in 125 characters
- [ ] Carousel: one point per slide, no slide overloaded
- [ ] Hashtag count: 10 max (quality over quantity)
- [ ] Sources cited in research summary

---

## Error Handling

| Issue | Resolution |
|-------|-----------|
| yt-dlp not installed | WebFetch fallback; note video frames unavailable |
| URL blocked or private | Ask user to paste the content text directly |
| No fact-check sources found | Run 2 more varied queries; mark UNVERIFIED if still nothing |
| Claim is pure opinion | Label OPINION, skip fact-check, note source credibility only |
| banana not configured | Output visual brief only; add note to run /banana setup |
| No captions on video | Frame analysis only; note transcript unavailable |
| Non-English content | Translate claims to English before searching; note original language |
| Story is fully false | Write a debunking script instead — same format, different angle |

---

## Output Sequence

Always present in this exact order:

```
1. VERIFICATION REPORT
   Claim 1: [text] → [VERDICT] — [source]

   Example:
   Claim 1: "75% of Google searches end without a click" → VERIFIED — SparkToro (2024), confirmed by SimilarWeb
   Claim 2: "AEO replaced SEO in 2023" → FALSE — SEO still primary; AEO is additive (Reuters, Search Engine Journal)
   Age check: Story originally from 2021, resurfaced without update — flag as OUTDATED context
   Source credibility: Tier 3 (personal blog, no byline)
   Overall verdict: MISLEADING — core stat verified but framing exaggerates AEO dominance

   Age check: [finding]
   Source credibility: [tier]
   Overall verdict: [summary]

2. RESEARCH SUMMARY
   5-7 key findings beyond the original source, with sources cited

3. HOOK OPTIONS (A / B / C)
   [Wait for user selection]

4. SCRIPT
   [After hook chosen — structured with labels]

5. FORMAT OUTPUT
   [After format chosen — image / carousel / video JSON]

6. EXTRAS
   Caption variants, hashtags, posting time, A/B suggestion
```
