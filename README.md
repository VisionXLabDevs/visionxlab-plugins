# VisionXLab Plugins

![VisionXLab Plugins Banner](banner.png)

> **AI video prompt generator for Claude Code and Cowork** — generate production-ready prompts for Kling AI, Runway Gen-4, Google Veo 3, and Hailuo AI with a single command.
> The fastest way to go from idea to AI video prompt, directly inside your AI coding assistant.

Generate optimized AI video prompts for every major video model without switching tools or tabs.
One `/videoprompt` command auto-routes your concept to the right model — cinematic, dialogue, transformation, or product ad.

Built for video marketers, content teams, and AI-native agencies who produce AI-generated video at scale.
Works as a Claude Code plugin and Cowork integration — install once, prompt smarter across Kling, Runway, Veo, and Hailuo.

Open source and free to use, maintained by Vision Lab Agency — the team that runs campaigns on all four models daily.
*The AI writes the prompts. The AI makes the video. We're just here for the vibes — and the invoices.*

---

**Version:** 2.0.0 | **Author:** Vision Lab Agency | **Contact:** app@visionxlab.cz

---

## Supported Models

| Model | Strengths |
|-------|-----------|
| **Kling AI** (3.0, O1, 2.6+) | Image preservation, I2V, portrait animation, lip sync |
| **Runway** (Gen-4, Gen-4.5) | Cinematic realism, complex physics, T2V, stylization |
| **Google Veo** (3, 3.1) | Native audio generation (dialogue + SFX + ambience) |
| **Hailuo AI** (02, 2.3) | Transformations, morphing, narrative-driven motion |

---

## Quick Start (Claude Code)

Use the `/videoprompt` command:

```
/videoprompt kling animate this portrait with a subtle smile and wind in hair
/videoprompt runway cinematic drone shot over misty mountains at golden hour
/videoprompt veo woman says "try this today" in a bright modern kitchen
/videoprompt hailuo ice cube slowly melting and transforming into a blooming rose
/videoprompt auto luxury watch product ad with dramatic lighting
/videoprompt all man walking through a busy Tokyo street at night
/videoprompt improve [paste your existing prompt here]
/videoprompt translate runway [paste a Kling prompt to convert]
```

---

## Skills Included

| Skill | What it does |
|-------|--------------|
| `universal-director` | Auto-routes to best model, batch generation, ad workflows |
| `kling-prompt` | Priority-structured prompts with quality boosters (40–80 words) |
| `runway-prompt` | Minimal camera-first prompts, no negative prompts (20–100 words) |
| `veo-prompt` | 100–150 word prompts with full audio layer (dialogue, SFX, ambience) |
| `hailuo-prompt` | Temporal-sequenced narrative prompts (40–100 words) |
| `prompt-improver` | Detects 10 common mistakes, fixes & translates between models |

---

## Ad Production Workflow

For video ads, the plugin routes different shot types to different models:

| Shot Type | Best Model | Why |
|-----------|-----------|-----|
| Talking head / dialogue | Veo 3.1 | Native audio + dialogue lip sync |
| Full body animation | Kling | Best image preservation |
| Facial close-up with emotion | Hailuo | Nuanced expression control |
| Product hero shot | Kling (I2V) or Runway (T2V) | Clean motion, pristine detail |
| Lifestyle B-roll | Runway Gen-4.5 | Maximum realism |
| Before/after transformation | Hailuo | Morphing is its signature strength |
| Cinematic brand film | Runway Gen-4.5 | Physics accuracy + stylization |

---

## Installation

**Claude Code:** Copy plugin folder to your Claude Code plugins directory, or install via marketplace.

**Cowork:** Import via the Plugins panel.
