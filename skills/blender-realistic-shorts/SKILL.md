---
name: blender-realistic-shorts
description: Produce 9:16 realistic 3D animated Shorts with headless Blender (EEVEE) driven entirely by Python — shared world/hero modules, per-shot act modules, per-frame pure-function animation, compositing with captions, SFX and -14 LUFS mux. Use when making 3D explainer/build animations with Claude Code.
---

# Realistic 3D Shorts with headless Blender

Look target: "premium game render" — stylised/low-poly shapes are fine, realism comes from LIGHT: EEVEE raytracing + AO/GI, soft shadows, glossy/refractive glass, water, warm interior lights, saturated sunny sky. No toon outlines.

## Project layout (one folder per episode)
```
script.txt  words.json  voiceover.wav     # TTS with word timestamps (ElevenLabs "with-timestamps" or similar)
timeline.py   # SHOTS = [(name, t0, t1), ...] cut on spoken words; END = last word + 0.9 s
look.py       # render settings: setup(res, half) -> camera, sun, EEVEE options
world.py      # the set (seabed / city / cliff): build(), update(X, t) for ambience (fish, cars, clouds)
hero.py       # the star object + characters + EVERY persistent part, with an animation API; reset(X, t)
acts_a..e.py  # shot logic: build(X) props, ACTS = {shot: fn(X, t, a, b) -> camera dict}, GRP = {shot: groups}
shots.py      # framework: builds everything once, per frame: set visible groups, reset, call act, render
compose.py    # grade + captions + small labels/counters over frames/  -> comp/
sfx.py        # one unique sound per on-screen event (from events_*.json), music bed, lowpass, levels
make_video.sh # ffmpeg mux, measure final loudness, correct to -14 LUFS
```

## Non-negotiable rules
1. **Every act is a pure function of t.** Frames render out of order in several processes. No keyframes, no state carried between frames.
2. **Render with a per-frame Python loop** (`update(t)` → `render(write_still=True)`, skip existing files). It's restartable and parallel.
3. **The hero module owns every persistent part** (supports, piles, hoses…). Shots only animate it through the API. Otherwise later shots "lose" parts and continuity breaks.
4. **Freeze shared modules once marked ready.** Changing world/hero/look later forces a full re-render. Fix in act files instead.
5. **Check highlights on every still**: no blown-out white surfaces (dim interior lights per shot, e.g. `lights(X, k)`).
6. **Camera never stops**; parts animate in (crane, slide, pop with stagger + overshoot); every problem is shown failing.

## Performance (learned the hard way)
- Outline/Freestyle passes are extremely expensive even on geometry that draws no lines — avoid them.
- Hide what's tiny or off-screen per shot (groups). Keep build time < 5 s; one slow build stalls every agent.
- 8–24 samples is usually enough; measure seconds/frame early and tune.
- 3 Blender processes max on a 16 GB laptop; more just thrashes swap. One render manager owns all renders.
- Keep the machine awake: `caffeinate -dimsu -w <pid>`; plug it in. A sleeping laptop renders 1 frame per 15 min.

## Finishing
- Captions: 2–3 words, white bold, centred, current word subtly highlighted. Small labels only where a number matters.
- Sound: every sound tied to a visible action, none repeated, ~18 dB under voice, music ~25 dB under; mux only after every events file exists and every frame is composed.
- Measure loudness on the final file (`ffmpeg -af ebur128`), target -14 LUFS.
- Before delivering: contact-sheet 20 frames across the video and look at them.
