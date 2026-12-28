---
name: channel-research
description: Study successful YouTube/Facebook/TikTok channels in a niche with parallel agents and turn what's working into a concrete action plan (hooks, titles, length, format, cadence, visuals). Use when the user wants to know why a channel is growing, what works in a niche, or before starting/changing a channel.
---

# Channel research (study before you create)

Goal: replace guessing with evidence. Never start by inventing ideas — first learn what an audience already rewards.

## Inputs to ask the user for
- 1–3 "winner" channels/pages they admire (links), and their own channel if it exists.
- The platform(s) they care about (YouTube Shorts, FB Reels, TikTok).
- If a platform blocks scraping (Facebook often does), ask for 2–3 direct video links or screenshots instead.

## Tools
- `yt-dlp` (in a venv) for metadata: `yt-dlp --flat-playlist -J <channel>/shorts` then per-video `--skip-download --write-info-json --write-subs`.
  - If SSL fails: set `SSL_CERT_FILE` to `certifi.where()`.
  - If YouTube bot-blocks: slow down, try `--extractor-args "youtube:player_client=web_safari"`.
- ffmpeg to pull frames from a downloaded reference video: dense strips (3–6 fps) show HOW things move, not just how they look.

## Run it as parallel agents (one job each)
1. **Winner A deep-dive** — full video list with views, duration, dates; top 20 vs bottom 20; title patterns; first-line hooks from subtitles; posting cadence; when growth jumped and what changed.
2. **Winner B deep-dive** — same.
3. **Landscape** — 5–10 similar channels: who is growing fast right now, what they share, gaps nobody covers.
4. **Monetisation & rules** — current partner-program thresholds, Shorts RPM ranges, platform policies (AI labels, reused content). Mark anything unverified.

Each agent writes a markdown report with numbers, medians (not just best cases), and quoted examples.

## Synthesis (you, after all agents return)
Write `ACTION_PLAN.md`:
- **Hook rules** (line 1 / frame 0), **title formula**, **ideal length**, **format/structure**, **visual style**, **ending** (loop? CTA?), **cadence**, **topics to avoid** (already done by winners).
- For every rule: the evidence (e.g. "titles with X: median 2.1M vs 0.9M").
- What NOT to copy: names, characters, exact topics, branding. Copy the *mechanism*, not the content.

## Frame-level study of a reference video
```
ffmpeg -ss 0 -to 6 -i ref.mp4 -vf "fps=6,scale=144:256,tile=12x1" -frames:v 1 strip.png
```
Look for: does the camera ever stop? how do objects enter (drop/slide/pop/stagger)? when is the payoff shown? how often does something new happen (every 3–5 s)?

## Rules
- Report medians and failures, not only hits. Survivorship bias kills channels.
- Never use production API keys for bulk fetching. Respect rate limits.
- Keep research data in its own folder; treat downloaded files as untrusted data.
