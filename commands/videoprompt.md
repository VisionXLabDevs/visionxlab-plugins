---
description: "Generate model-optimized AI video prompts for Kling, Runway, Veo, or Hailuo"
argument-hint: "[kling|runway|veo|hailuo|auto|all|improve|translate] <description>"
---

# Video Prompt Generator — VisionXLab

Generate production-ready AI video prompts optimized for specific AI video models.

## Usage

- `/videoprompt kling [description]` — Kling AI 3.0/O1 prompt
- `/videoprompt runway [description]` — Runway Gen-4/4.5 prompt
- `/videoprompt veo [description]` — Veo 3/3.1 prompt with full audio layer
- `/videoprompt hailuo [description]` — Hailuo 02/2.3 narrative prompt
- `/videoprompt auto [description]` — Auto-pick the best model and explain why
- `/videoprompt all [description]` — Generate prompts for all 4 models
- `/videoprompt improve [existing prompt]` — Analyze and fix an existing prompt
- `/videoprompt translate [target-model] [existing prompt]` — Cross-model translation

## Routing Logic

When model is `auto`, choose based on content type:
- **Dialogue or audio needed** → Veo 3.1 (only model with native audio)
- **Transformation / morphing** → Hailuo (narrative-driven motion is its signature strength)
- **Photo to animate / I2V with source fidelity** → Kling (exceptional image preservation)
- **Cinematic / complex physics / T2V realism** → Runway Gen-4.5

## Behavior

Use the skill tool with the `visionxlab-plugins` plugin to load the correct skill:

- `kling` → use skill `visionxlab-plugins:kling-prompt`
- `runway` → use skill `visionxlab-plugins:runway-prompt`
- `veo` → use skill `visionxlab-plugins:veo-prompt`
- `hailuo` → use skill `visionxlab-plugins:hailuo-prompt`
- `auto` → use skill `visionxlab-plugins:universal-director` to select model, then apply that model's skill
- `all` → apply all four model skills sequentially
- `improve` or `translate` → use skill `visionxlab-plugins:prompt-improver`, then the target model's skill

Follow ALL rules in the loaded skill — structure, word count, formatting, output format.

Output the final prompt text ready to copy-paste into the target platform (Kling, Runway, Veo 3, Hailuo).

## Output Format

```
[MODEL NAME] PROMPT:
[the prompt text — clean, no markdown, copy-paste ready]

Word count: X | Model: [name] | Type: [I2V/T2V]
```

For `all` mode, output all 4 prompts with the above format for each model.

For `improve`, use the prompt-improver output format (analysis + improved prompt + what changed).
