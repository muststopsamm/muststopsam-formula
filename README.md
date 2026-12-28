# Claude Code Shorts Playbook: free skills

Six Claude Code skills for researching niches and making realistic 3D Shorts and animated map Shorts with agent swarms.

## Install
Easiest: drag the `skills` folder into the Claude Code chat and say "install these skills for me".

Manual: Copy each folder in `skills/` into `~/.claude/skills/` (or into `.claude/skills/` inside a project). Restart Claude Code. The skills load automatically when a task matches, or ask for one by name.

## Order to use them
1. `channel-research`: give it 2–3 winning channels in YOUR niche. You get `ACTION_PLAN.md`.
2. `idea-vetting`: give it your own raw ideas. You get scored, sharpened topics with sources.
3. `shorts-script-formula`: write the script.
4. `blender-realistic-shorts`: build the animation (needs Blender 4.2+ and ffmpeg).
5. `map-history-shorts`: the map niche (satellite map + flag characters + captions).
6. `agent-swarm-production`: split the episode across parallel agents to go faster.

## Also inside
- `PROMPTS.md` has every prompt from the article, ready to copy and paste
- `ARTICLE.md` is the full write-up

## You'll need
- Claude Code
- Blender (free), ffmpeg, Python 3
- `yt-dlp` for research
- A TTS service with word timestamps for the voiceover (any provider)

Never paste API keys into prompts or files you share. Keep them in a `.env` file that you never upload.
