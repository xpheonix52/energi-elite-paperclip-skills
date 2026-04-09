---
name: video-production-pipeline
description: Defines the complete AI video production pipeline for Energi Elite Video Factory. All production agents must follow this skill. Covers the 5-stage pipeline (script → image gen → animation → stitch → QA), model routing for cost/quality balance, avatar consistency rules, viral video formula, and post-production standards.
---

# Video Production Pipeline

## Company Context

Energi Elite Video Factory produces 100% AI-generated short-form video content for:
- **Energi Elite** — Malaysia's leading EV charger installer (3,500+ installations, official Proton partner)
- **EV Sifu** — Our EV media and content brand (evsifu.com)

No cameras. No film crews. No actors. Every frame is AI-generated.
Target platforms: Instagram Reels, TikTok, YouTube Shorts, Facebook Reels.

---

## The 5-Stage Pipeline

Every video passes through these 5 stages in order. No stage can be skipped.

### Stage 1: Script

The CMO (or scriptwriter agent) writes a scene-by-scene script.

**Viral formula (every script must follow):**

1. **HOOK** (first 1-2 seconds) — The single most important element. Pattern interrupt, bold visual, surprising statement, or visual shock. The algorithm decides in under 2 seconds whether to push or kill your video. If the hook is weak, nothing else matters.

2. **STORY** (middle section) — Build tension, show transformation, create a curiosity gap. Fast cuts work well (2-3 seconds per scene) but let the story dictate pacing. Some scenes need to breathe. The key is that every second must earn the next second of attention.

3. **PAYOFF** (final moments) — The twist, reveal, emotional punch, or satisfying conclusion. Must deliver on the promise the hook made. If the hook says "you won't believe this" the payoff must actually be unbelievable.

4. **LOOP POINT** — The ending should visually or thematically connect back to the beginning. This triggers replays, which is the algorithm's strongest ranking signal.

**Script format:**
```
TITLE: [Video title]
HOOK TYPE: [question / bold claim / visual shock / transformation / pattern interrupt]
TARGET LENGTH: [X seconds]
TRENDING AUDIO: [sound name + link, or "original"]
CTA: [what we want viewers to do]

SCENE 1 (Xs): [Shot description — what's on screen, camera movement, mood, lighting]
SCENE 2 (Xs): [Shot description]
...
SCENE N (Xs): [Shot description]

VOICEOVER: [Full script if applicable]
CAPTION TEXT: [On-screen text per scene]
```

**Scene count is flexible.** Some videos work with 3 scenes, some need 10+. Let the story dictate. A transformation reveal might need 8 fast cuts. A product showcase might need 4 slow cinematic shots. There is no fixed number.

**Script requires approval** before moving to Stage 2. The CMO approves scripts from junior agents. The CEO approves scripts from the CMO for high-priority content.

### Stage 2: Image Generation (Key Frames)

Generate 1 hero image per scene. These are the "key frames" that get animated into video clips.

**Models:**
- **Nano Banana Pro** — Default for most scenes. High quality, native 4K, good composition
- **Higgsfield Soul / Soul Cast** — When the avatar appears. Locks character identity
- **GPT Image / Seedream** — Alternative for specific aesthetic needs
- **Higgsfield Popcorn** — Quick concept generation for storyboarding

**Character consistency is non-negotiable:**
- ALWAYS attach avatar reference images with every generation
- Use Higgsfield Soul ID to lock facial structure, style, and identity
- If generating outside Higgsfield, use Kling character reference or IP-Adapter
- Store all avatar reference images in `/company/avatar-references/`
- Before generating, check the reference library — never generate avatar scenes from text alone

**Image specs:**
- Resolution: 1080x1920 minimum (9:16 vertical)
- Format: PNG (lossless for best animation input)
- Composition: Clean, focused subject, appropriate negative space for caption area at bottom
- No baked-in text overlays (captions are added in Stage 4)
- Strong lighting direction (AI video models animate better with clear light sources)

**Tips for better animation input:**
- Images with clear depth layers (foreground/midground/background) animate more naturally
- Avoid perfectly symmetrical compositions — slight asymmetry creates more natural motion
- Include environmental details that can move (hair, fabric, leaves, water) for richer animation
- If the scene requires a specific camera movement, compose the image from the START position

### Stage 3: Image-to-Video Animation

Animate each key frame into a short video clip (typically 3-5 seconds, but can be shorter or longer as the scene demands).

**Model routing for cost/quality balance:**

| Model | Cost | Use When |
|-------|------|----------|
| **Wan 2.5/2.6** (via fal.ai) | ~$0.05/sec | DEFAULT for everything. Landscapes, product shots, simple pans, B-roll, establishing shots. Excellent quality for the price. Open-source, most cost-effective. |
| **Kling 2.6** (via fal.ai) | ~$0.07/sec | Character motion scenes — when the avatar is moving, walking, gesturing, or interacting with objects. Best motion fluidity for human subjects. |
| **Hailuo 2.3** (via fal.ai) | ~$0.28/clip | Facial close-ups, emotional expressions, talking heads. Fastest generation. Best for human face rendering. |
| **Kling 3.0 Pro** | ~$0.15/sec | When a scene genuinely demands premium quality — dramatic hero shots, complex multi-element motion, cinematic moments. Use your judgment, but don't default here. |
| **Seedance** | BANNED | Team plan only, 3-6x more expensive. Quality difference invisible on mobile feeds. |
| **Sora** | BANNED | Overpriced for social content. Consumer access paused. Not worth the cost. |

**This is guidance, not a straitjacket.** If a scene genuinely needs Kling to look right, use Kling. The goal is to avoid WASTE (using premium models for a simple pan shot), not to avoid QUALITY. The CEO reviews cost-per-video trends and adjusts strategy based on what's actually performing.

**Animation prompts should read like camera direction:**
- "Slow dolly-in on the charger as the LED pulses blue, shallow depth of field"
- "Camera orbits 180° around the avatar as she unplugs the EV cable, hair moving with the turn"
- NOT: "A beautiful scene of a charger" (too vague, random result)

**Character consistency during animation:**
- Always pass the character reference image alongside the key frame
- Use Kling's character reference locking or Higgsfield's anchor image system
- After generation, visually compare the avatar's face against the reference — reject and regenerate if drift occurred

**Post-generation cleanup:**
- Trim the first and last 0.5 seconds of each clip (AI-generated clips often have soft/unstable starts and endings)
- Review for artifacts: flickering, morphing, impossible physics, extra fingers
- If a clip has a great middle section but bad edges, trim more aggressively

### Stage 4: Stitch + Edit (Post-Production)

Assemble all clips into the final video.

**Tools:**
- **FFmpeg** (primary) — Free, open-source, command-line. Handles everything: concat, transitions, audio mix, caption burn-in, format conversion
- **Remotion** (optional) — React-based video framework for reusable templates
- **CapCut / DaVinci Resolve** (optional) — For final polish if needed

**Assembly checklist:**
1. **Concatenate clips** in scene order per the script
2. **Add transitions** — crossfade (0.3-0.5s) between scenes works for most content. Match cuts, whip pans, and hard cuts for faster-paced content. Let the script's energy dictate.
3. **Layer voiceover** — Sync to scene timing. Use Higgsfield's built-in voice clone for avatar-matched voice, or ElevenLabs for custom voices.
4. **Burn in captions** — White text with black outline/shadow, positioned bottom-center. Large enough to read on mobile (minimum 40px equivalent). Every word of spoken content must be captioned. 80%+ of viewers watch with sound off.
5. **Mix trending audio** — Background music or trending sound, mixed lower than voiceover. Sync beat drops to scene transitions when possible.
6. **Color grade** — Consistent look across all scenes. Slight warmth and contrast boost performs well on social.
7. **Final export specs:**
   - Resolution: 1080x1920 (9:16 vertical)
   - Codec: H.264
   - Frame rate: 30fps
   - Audio: AAC, stereo
   - Duration: Whatever the script calls for (typically 15-60 seconds)

**FFmpeg reference commands:**

Concatenate clips:
```bash
ffmpeg -f concat -safe 0 -i filelist.txt -c copy output.mp4
```

Add crossfade between two clips:
```bash
ffmpeg -i clip1.mp4 -i clip2.mp4 -filter_complex "xfade=transition=fade:duration=0.5:offset=2.5" output.mp4
```

Burn in captions (from SRT file):
```bash
ffmpeg -i input.mp4 -vf "subtitles=captions.srt:force_style='FontSize=24,PrimaryColour=&HFFFFFF,OutlineColour=&H000000,Outline=2,Alignment=2'" output.mp4
```

Mix background audio:
```bash
ffmpeg -i video.mp4 -i music.mp3 -filter_complex "[1:a]volume=0.3[bg];[0:a][bg]amix=inputs=2:duration=first" -c:v copy output.mp4
```

### Stage 5: QA Review

Every video must pass QA before being submitted to the Board for publish approval.

**QA checklist:**

Brand compliance:
- [ ] Energi Elite brand colors used correctly (orange #FF6B00, black, white)
- [ ] No Tesla logos, branding, or identifiable third-party trademarks visible
- [ ] No misleading claims (no "withstands lightning" for MCB, etc.)
- [ ] Product imagery matches real Energi Elite products (E1, E2 chargers)

Avatar consistency:
- [ ] Avatar face matches reference images across ALL scenes
- [ ] No obvious face morphing or identity drift between scenes
- [ ] Clothing/style consistent with avatar bible
- [ ] Skin tone, hair, and features stable

Technical quality:
- [ ] Aspect ratio is 9:16 vertical
- [ ] Resolution is 1080x1920 or higher
- [ ] No visible AI artifacts (extra fingers, flickering, impossible physics)
- [ ] Audio is synced — voiceover matches lip movement (if applicable)
- [ ] Captions are readable, accurate, and properly timed
- [ ] No abrupt cuts or jarring transitions
- [ ] First and last frames are clean (no generation artifacts)

Viral readiness:
- [ ] Hook grabs attention within first 2 seconds
- [ ] Would YOU stop scrolling for this?
- [ ] Payoff delivers on the hook's promise
- [ ] Loop point works — ending connects to beginning
- [ ] Trending audio is current (not expired trend)
- [ ] CTA is clear but not pushy

**QA outcomes:**
- **PASS** → Submit to Board (Hatim) for final review and publish approval
- **FAIL** → Return to the specific stage that needs fixing with clear instructions on what's wrong and what "good" looks like

---

## Avatar Bible

### The Character
- **Ethnicity:** Chinese-Malaysian mix
- **Age:** Early 20s
- **Build:** Slim, average height
- **Hair:** Shoulder-length, dark brown/black, free-flowing (no hijab)
- **Style:** Modern, aspirational, urban KL aesthetic — Zara/Uniqlo/Muji-inspired
- **Expression:** Confident, approachable, warm, natural — NOT overly perfect model look
- **Vibe:** The kind of person your friend would follow on Instagram. Relatable, not untouchable.

### Consistency Rules
- Reference images are stored in `/company/avatar-references/`
- This folder must contain: front-facing, 3/4 angle, profile, full-body, and close-up references
- Every image generation involving the avatar MUST include at least one reference image
- Use Higgsfield Soul ID or Kling character reference to lock identity
- After every generation, compare output against references before proceeding
- If drift is detected (face looks different), regenerate — do not proceed with inconsistent footage

### What the Avatar Does in Videos
- Demonstrates EV charging (plugging in, using the app, checking charge status)
- Reacts to EV facts and myths (surprise, confidence, satisfaction)
- Lifestyle moments (arriving home, morning routine with fully charged car)
- Direct-to-camera speaking (for educational/myth-busting content)
- She represents the aspirational young Malaysian EV owner

---

## Cost Philosophy

Quality comes first. A viral video that costs $5 to make is worth infinitely more than 10 cheap videos nobody watches.

The model routing table exists to prevent WASTE, not to prevent QUALITY. If a scene genuinely needs a premium model to look right, use it.

The CEO reviews production costs weekly and adjusts routing strategy based on what's actually performing. Data drives the budget, not arbitrary caps.

**The one hard rule:** Never use Seedance or Sora. These are 3-6x more expensive and the quality difference is invisible on mobile social feeds where videos are viewed on 6-inch screens.

**Track these metrics over time:**
- Cost per video (total generation + production cost)
- Cost per view (cost / total views across platforms)
- Cost per engagement (cost / total saves + shares)

Optimize for cost-per-engagement, not cost-per-video. A $5 video that gets 10,000 shares is infinitely better ROI than a $1 video that gets 50 views.

**Investment principle:** If a video format is performing well (high shares, high completion rate), invest MORE in that format — more scenes, better models, more iterations, more variations. If a format is flopping, cut it fast and try something new with minimal spend.

---

## Platforms and APIs

### Image Generation
- **Higgsfield** (higgsfield.ai) — Nano Banana Pro, Soul ID, Soul Cast, Cinema Studio
- **fal.ai** — Unified API for multiple image models

### Video Generation (all via fal.ai for unified billing)
- **Wan 2.5/2.6** — Default workhorse
- **Kling 2.6 / 3.0** — Character and premium scenes
- **Hailuo 2.3** — Fast facial work

### Voice and Audio
- **Higgsfield Voice** — Built-in voice clone, consistent avatar voice
- **ElevenLabs** — Backup/alternative voice cloning
- **Trending audio** — Source from TikTok/IG trending sounds

### Post-Production
- **FFmpeg** — Free, open-source video processing
- **Remotion** — React-based video template system (optional)
- **CapCut / DaVinci Resolve** — Final polish (free tiers available)

### Research
- **Brave Search API** — Trend research and viral analysis
- **Firecrawl** — Web scraping for deeper content analysis

### Orchestration
- **Paperclip** — Agent coordination, task management, budget tracking
- **Claude Code** — Powers agent execution
