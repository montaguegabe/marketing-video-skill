# Marketing Video Skill

A local agent skill for turning raw ideation transcripts, interview transcripts,
and rough marketing notes into planned and rendered promo videos.

The skill workflow is:

1. Extract hooks, claims, CTAs, visual motifs, and risky passages from raw text.
2. Create a rough markdown video plan with to-camera lines, visuals, and music.
3. Convert the plan into the local `recipe.json` timeline format.
4. Use the project's existing render script and ffmpeg conventions to produce
   the video.

The skill explicitly forbids copying or hard-coding API keys from reference
movie folders. Generator scripts should read credentials from environment
variables.

## Local Source Install

For local development, symlink the source skill folder into the agent skill
directories. Replace `$SKILL_SOURCE_DIR` with the absolute path to this cloned
repo on your machine.

```bash
rm -rf ~/.agents/skills/marketing-video
ln -s "$SKILL_SOURCE_DIR/skills/marketing-video" ~/.agents/skills/marketing-video

mkdir -p ~/.claude/skills
rm -rf ~/.claude/skills/marketing-video
ln -s ../../.agents/skills/marketing-video ~/.claude/skills/marketing-video
```

## Install with `vercel-labs/skills`

```bash
# List available skills
npx skills add gabemontague/marketing-video-skill --list

# Install the included skill
npx skills add gabemontague/marketing-video-skill --skill marketing-video
```

Optional flags:

- `-g` to install globally
- `-a claude-code` (or other agent names) to target specific agents

## Included Skills

- `marketing-video` - Create marketing videos from raw ideation transcripts using a markdown planning pass, recipe timelines, visual/music cue planning, and local ffmpeg rendering conventions.
