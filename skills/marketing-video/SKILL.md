---
name: marketing-video
description: >-
  Use this skill when turning raw ideation transcripts, interview transcripts,
  voice memos, or rough text notes into a planned and rendered marketing promo
  video using markdown planning, timeline recipes, visual/music cue planning,
  and local ffmpeg render scripts.
version: 0.1.0
---

# Marketing Video

Create a marketing video from raw ideation material, moving from loose transcript
to rough plan to a renderable recipe. Prefer the project's existing movie
folder conventions and scripts over inventing a new format.

## Core Rule

Never copy, print, commit, or hard-code API keys, tokens, credentials, or private
URLs found in the source folder. If a visual or music generator needs credentials,
read them from environment variables and document the expected variable names.

## When To Use

Use this skill when the user wants to:

- turn a raw ideation transcript or text file into a marketing video concept
- extract good spoken lines, hooks, claims, objections, CTAs, or visual motifs
- plan what should be said to camera and what visuals/music should play
- create or adapt a `recipe.json` timeline for a local render script
- render a short promo, teaser, launch video, founder video, event ad, or product
  marketing clip

## Intake

1. Identify the source material.
   - Raw text may be a `.txt`, `.md`, `.json`, transcript export, or pasted text.
   - If there are media files, inspect filenames, durations, and available
     transcript sidecars before deciding what can be cut directly.
2. Inspect the current movie folder read-only before planning.
   - Look for `recipe.json`, `render.py`, `takes/`, `clips/`, `visuals/`,
     `music/`, transcript markdown, and transcript JSON files.
   - Do not modify an existing reference folder unless the user explicitly asks.
     Create a new working folder or new files only where the user wants the video
     built.
3. Note constraints before writing the plan.
   - Target runtime, aspect ratio, platform, audience, offer, deadline, brand
     tone, required CTA, source footage available, and whether visuals/music can
     be generated.

## Idea Extraction Pass

Read the raw transcript for usable marketing material, not for a chronological
summary. Capture:

- strongest hook lines
- concrete claims, facts, names, dates, locations, and offer details
- emotional turns: problem, tension, insight, proof, solution, invitation
- quotable camera lines and lines that should be rewritten for camera
- visual nouns and actions that can become b-roll prompts
- credibility moments and social proof
- risky, confusing, inflammatory, or off-message passages to avoid

Write this as a concise markdown artifact, usually `01-idea-extract.md`, with:

```markdown
# Idea Extract

## Useful Raw Ideas
- ...

## Best Lines
- Speaker: "..."

## Narrative Angles
- ...

## Avoid
- ...

## Open Questions
- ...
```

## Rough Markdown Video Plan

Before touching render files, create a rough markdown plan. It should be readable
by a non-editor and specific enough to become a timeline recipe.

Use this structure, usually in `02-video-plan.md`:

```markdown
# Marketing Video Plan

## Goal
- Audience:
- Desired action:
- Runtime:
- Format:

## Narrative Arc
1. Hook
2. Problem
3. Insight
4. Solution
5. Proof or invitation
6. CTA

## Beat Plan
| Time | Speaker / Camera Line | Visuals | Music / Sound | Notes |
| --- | --- | --- | --- | --- |
| 0:00-0:04 | ... | ... | ... | ... |

## To-Camera Script
> ...

## Visual Shot List
- ...

## Music Direction
- ...
```

Keep the first version rough and useful. Prefer simple camera language over
polished ad copy until the narrative works.

## Recipe Format

When a local `render.py`/`recipe.json` pattern exists, follow it. The common
format is:

- `settings.resolution`: `[1920, 1080]` or the project target
- `settings.fps`: usually `30`
- `settings.music.volume`: background level under voice
- `settings.music.voice_volume`: dialogue level
- `settings.music.cues`: cue objects with `file`, `offset`, and `note`
- `settings.text_style` and `settings.caption_style`: overlay defaults
- `timeline`: ordered beat objects
- `total_estimated_duration_seconds`
- `notes`: editing rationale and trim guidance

Each timeline beat should usually include:

```json
{
  "id": "beat1_opening_hook",
  "description": "Short editor-facing description",
  "caption": "Optional caption text",
  "duration": 4.0,
  "transition_in": "crossfade",
  "audio_transition_in": "cut",
  "layers": {
    "video": {
      "source": "takes/t1.mov",
      "trim_start": 0.0,
      "trim_end": 4.0,
      "note": "Exact line or visual purpose"
    },
    "audio": "from_video",
    "b_roll_cutaways": [
      {
        "source": "visuals/1_opening_hook.mp4",
        "insert_at": 1.4,
        "duration": 1.5,
        "note": "What the cutaway should reinforce"
      }
    ],
    "text_overlay": {
      "text": "PRODUCT OR EVENT\nShort supporting line",
      "position": "lower_third",
      "fade_in": 0.5
    }
  }
}
```

Use `audio: null` for silent title/end-card beats. Use separate audio objects
only when a take's voice should play over different b-roll:

```json
"audio": {
  "source": "takes/t2.mov",
  "trim_start": 0.8,
  "trim_end": 5.9,
  "note": "Line spoken over b-roll"
}
```

## Visual Planning

Create a visual plan before generating assets. Prefer real product, venue,
speaker, event, and UI footage when available. Use generated visuals only for
metaphors, unavailable b-roll, or atmosphere that supports the message.

For generated visual prompts:

- keep prompts text-free unless the render system intentionally overlays text
- state aspect ratio and duration
- specify action, subject, camera movement, lighting, and style
- avoid dark generic stock footage if the viewer needs to understand the offer
- number assets to match recipe beat IDs, such as `visuals/1_opening_hook.mp4`

Never hard-code provider keys in generation scripts. Use environment variables,
for example `GOOGLE_API_KEY`, `OPENAI_API_KEY`, or provider-specific names.

## Music Planning

Music should support the emotional arc without fighting voice:

- keep dialogue dominant
- use instrumental tracks unless lyrics are explicitly wanted
- write cue notes by narrative purpose, not only filename
- avoid abrupt hype drops unless the brand and platform call for it
- include missing-track fallbacks in notes so the render still works

Typical cue structure:

```json
{"file": "opening-tech-ambient.mp3", "offset": 0, "note": "Minimal intro bed"}
```

## Render Workflow

1. Validate referenced media paths before rendering.
2. Render with the local script when present:

```bash
python3 render.py recipe.json output.mov
```

3. Watch for ffmpeg errors, missing music warnings, skipped beats, drift, and
   total duration mismatches.
4. Do a visual QA pass on the output.
   - Check first and last frames.
   - Confirm captions are readable and do not cover important faces/UI.
   - Confirm voice is intelligible over music.
   - Confirm b-roll does not hide punchlines that need a speaker's face.
   - Confirm CTA details are correct.

## Deliverables

For a normal request, produce or update:

- `01-idea-extract.md`
- `02-video-plan.md`
- `recipe.json`
- optional `visuals/visual-plan.md` or generation script
- rendered output, such as `output.mov` or `output.mp4`

If the user asks only for planning, stop after markdown planning and do not
create render artifacts.

## Quality Bar

- The first three seconds must make the viewer understand why to keep watching.
- Every beat needs a job: hook, clarify, prove, heighten, or convert.
- The plan should say what is spoken to camera and what plays visually at the
  same time.
- Cut filler, repeated setup, and internal planning talk from transcripts.
- Prefer concrete specificity over generic marketing language.
- Keep claims factual; flag uncertain claims instead of polishing them into
  confident copy.
