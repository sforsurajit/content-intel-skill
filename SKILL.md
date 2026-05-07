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
  version: 1.1.0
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

This skill runs natively in Claude Code using WebFetch and WebSearch.
No external tools required. yt-dlp and ffmpeg are optional enhancements only.

Detect input type from URL pattern:
- `youtube.com` / `youtu.be` → WebFetch transcript page + optional yt-dlp upgrade
- `instagram.com` / `fb.com` / `facebook.com` → WebFetch fallback (yt-dlp if available)
- Any other URL → WebFetch article pipeline

**Native-first approach (always run first):**
```
WebFetch "[URL]"  ← primary extraction for all URL types
WebSearch "site:youtube.com [video title] transcript"  ← for YouTube, find transcript
```

**Optional video upgrade** — check silently, do not block on failure:
```bash
yt-dlp --version 2>&1 | head -1
ffmpeg -version 2>&1 | head -1
```
If available, use them for deeper frame + transcript extraction.
If missing, proceed with WebFetch. Do not alert the user unless extraction fails entirely.

---

### Step 2: EXTRACT

**Video URLs (native path — no installation needed):**
```
WebFetch "[URL]"  ← extracts page title, description, auto-captions if exposed
WebSearch "[video title] full transcript"  ← finds third-party transcript sites
WebFetch top transcript result  ← read full transcript text
```

**Video URLs (enhanced path — if yt-dlp + ffmpeg available):**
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

Output in this order:

1. **Caption** (Instagram-optimized):
   - Hook line — first 125 characters MUST contain the most compelling sentence
   - Body — key insight in 2–3 sentences
   - CTA — one action line
   - Line breaks for readability

2. **Hashtags:** 3 niche-specific + 4 broad + 3 trending = 10 total

3. **MASTER IMAGE PROMPT**

Build the prompt layer by layer from the content's topic, niche, and core insight.
The goal: someone sees this image mid-scroll and their thumb stops.

**How to build each layer:**

SUBJECT LAYER — One hyper-specific scene that IS the insight, not illustrates it.
Never use generic stock photo descriptions. Ask: what single visual metaphor
captures the emotional core of this content?
❌ "a businessman looking at charts"
✅ "a lone executive standing at floor-to-ceiling glass in an empty 40th-floor office
   at 2am, city lights reflected in the glass, one hand pressed against it, screens
   behind him showing red graphs — the weight of a decision visible in his posture"

LIGHTING LAYER — Light creates emotion. Pick by niche:
- Finance / Business: single harsh side light, deep dramatic shadows, noir tension
- Health / Wellness: soft golden hour warmth, diffused window light, alive and clean
- Tech / AI: cold blue monitor glow, neon accent light, high-tech atmosphere
- Motivation / Self-help: powerful backlight, silhouette, cinematic lens flare
- Breaking news / Politics: raw overhead fluorescent, photojournalism documentary
- Lifestyle / Fashion: editorial softbox, fashion magazine quality, studio polish

COLOR LAYER — Niche psychology with exact hex codes:
- Finance: deep navy #0d1b2a + gold #d4af37 + white #f8f8f8 (authority, wealth)
- Health: forest green #2d6a4f + warm cream #f5f0e8 + coral #ff6b6b (vitality)
- Tech: black #0a0a0a + electric blue #0057ff + cyan #00d4ff (innovation, future)
- Motivation: charcoal #1c1c1c + fire orange #ff4500 + gold #ffd700 (power, drive)
- News: stark white #ffffff + bold red #cc0000 + black #111111 (urgency, truth)
- Lifestyle: dusty rose #e8c4b8 + sage #8faa8b + off-white #faf7f2 (aspirational)

COMPOSITION LAYER (non-negotiable for Instagram):
- Format: 4:5 portrait, 1080×1350px — never square, never landscape
- Rule of thirds: place subject at intersection points
- Breathing room: leave top 20% OR bottom 25% clear for text overlay if needed
- Depth: foreground element + midground subject + blurred background (bokeh)
- Eye path: composition must guide the eye to the emotional focal point

STYLE LAYER — Pick the one that matches the content:
- Photorealistic: "shot on Canon EOS R5, 85mm f/1.2, ISO 400, shallow depth of field"
- Editorial: "Vogue editorial, high fashion, professional studio lighting, retouched"
- Cinematic: "anamorphic lens, film grain, Kodak Portra 400 grade, movie still"
- Bold graphic: "graphic design, bold flat color blocks, Swiss typographic influence"
- Documentary: "Magnum Photos style, 35mm grain, raw and unposed, photojournalism"

QUALITY AMPLIFIERS (always append):
"ultra-detailed, 8K, award-winning photography, National Geographic quality,
trending on 500px, perfect composition, professional retouch, no artifacts"

NEGATIVE ELEMENTS (always exclude):
"no stock photo look, no generic pose, no flat lighting, no watermarks, no text,
no amateur composition, no oversaturation, no lens distortion, no bad anatomy"

---

Now output the fully built prompt in all 5 formats:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🎨  MASTER IMAGE PROMPT — paste into any AI image tool
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

── MIDJOURNEY ───────────────────────────────────────────
/imagine prompt: [full scene] [lighting] [colors] [composition]
[style] [quality amplifiers], Instagram 4:5 portrait,
1080x1350px, [niche aesthetic]
--ar 4:5 --v 6.1 --style raw --q 2

── DALL·E 3  (ChatGPT / API) ────────────────────────────
[Write as complete flowing sentences — DALL·E responds to
narrative description better than comma-tagged lists.
Describe exactly what the camera sees: foreground, subject,
background, light source, mood, time of day, and emotional
register. End with: "Shot in portrait format optimized for
Instagram. Photorealistic, cinematic quality."]

── STABLE DIFFUSION XL ──────────────────────────────────
Positive: [subject], [lighting style], [color palette],
[composition rule], [camera specs], [style tokens],
masterpiece, best quality, ultra-detailed, 8k uhd,
professional photography, award winning, sharp focus,
instagram worthy, bokeh background

Negative: ugly, deformed, noisy, blurry, low quality,
watermark, signature, oversaturated, washed out, amateur,
stock photo look, generic pose, flat lighting, bad anatomy,
extra limbs, duplicate, morbid, mutilated, out of frame

Settings: Steps 30 · CFG 7 · DPM++ 2M Karras · 864×1080px

── ADOBE FIREFLY / CANVA AI ─────────────────────────────
[Plain clear scene description — these tools prefer simple
sentences. One sentence for subject, one for mood/lighting,
one for style. Avoid technical camera specs. Include color
mood and "Instagram portrait, professional quality".]

── IDEOGRAM / LEONARDO AI ───────────────────────────────
[Optimized for these tools — more descriptive on atmosphere
and emotion, less on technical specs. If the design needs
text embedded in the image, specify exact words, font weight
"bold/light", and placement "top third / bottom bar".]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
💡 TIP: Run 4 variations, pick the strongest. Re-roll the
   lighting if the first batch feels flat. Midjourney and
   DALL·E 3 give the most consistent scroll-stopping results.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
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

**CAROUSEL IMAGE PROMPTS**

First define a STYLE ANCHOR — one shared aesthetic that locks all slides visually:
```
STYLE ANCHOR
Color palette: [dominant] + [accent] + [background] with hex codes
Typography direction: bold serif / clean sans / handwritten / editorial
Visual mood: [one sentence describing the consistent atmosphere]
Lighting: [one lighting style applied to every slide]
Format: 4:5 portrait, 1080×1350px across all slides
```

Then output a MASTER IMAGE PROMPT for each slide using the same 5-format structure
as the Image Post above. Each slide prompt must:
- Reference the Style Anchor explicitly ("same color palette as anchor")
- Have its own unique scene/subject that carries the slide's single point
- Vary composition slightly (alternating focal points) to create visual rhythm
- Maintain identical color palette and mood so the carousel feels designed, not random

Output slide prompts in a collapsible block labeled:
"SLIDE [N] PROMPT — [slide purpose]"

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
| yt-dlp not installed | Use native WebFetch + transcript search — no user alert needed |
| URL blocked or private | Ask user to paste the content text directly |
| No fact-check sources found | Run 2 more varied queries; mark UNVERIFIED if still nothing |
| Claim is pure opinion | Label OPINION, skip fact-check, note source credibility only |
| No captions on video | WebSearch for transcript; frame analysis if yt-dlp available |
| Non-English content | Translate claims to English before searching; note original language |
| Story is fully false | Write a debunking script instead — same format, different angle |
| Image prompt feels generic | Re-run the SUBJECT LAYER — push further on the visual metaphor |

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
