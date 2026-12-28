---
name: map-history-shorts
description: Make 40–60 s animated map Shorts (weird borders, geography anomalies, history and money stories) with real satellite imagery, flag characters, word-timed captions, unique timed SFX and loop endings. Use when the user wants geography / map / history explainer Shorts or Reels.
---

# Map history Shorts

A map story = **one surprising question about a place**, answered on a moving satellite map, with countries as little flag characters arguing about it.

## What works in this niche (from real results)
- **Topics:** weird borders, exclaves, a tiny place with a huge consequence, a country paying a crazy price for something, an old deal that still shapes today. Always tie it to a **familiar** country (USA, Russia, China, UK, Japan). Pure science topics did the worst.
- **Best performer pattern:** a weird rule + money + country vs country. Example: "Why [country] spent $[huge] on [tiny thing]".
- **Length:** 40–50 s did better than 70–100 s. Shorter + loop = more rewatches.
- **Retention benchmark:** the best one hit about 80% average viewed. If yours is under 60%, the hook or the first 3 seconds are the problem.
- **Facebook Reels often outperform YouTube Shorts early** for map content. Cross-post everywhere. Evenings (~9 pm local) did best.

## Title formulas
1. **How/Why gap:** "Why Nobody in [place] Pays [thing]", "Why [country] Can't Drive to [place]"
2. **Superlative + familiar anchor:** "The Smallest [X] That [country] Will Fight Over"
3. **Counterintuitive statement:** "The Land No Country Wants"

## Script shape (40–50 s, ~110–130 words)
```
Line 1: the title as a question, with a pointing word ("this tiny rock").
Line 2: a size/price comparison people can feel.
3–5 beats: history in quick jumps (year counters), each beat = one camera move.
Countries talk: 2–4 short funny lines from flag characters (different voices).
Last line: the punchline that answers line 1, and loops back into frame 1.
```
No "subscribe" mid-video. If you add a CTA, make it a 1-second end card *after* the punchline, and test it.

## Visual pipeline (two layers)
1. **Map layer:** a satellite map rendered frame-by-frame with camera moves (zoom, tilt, whip, iris), country fills and borders.
   - Imagery: free sources like Sentinel-2 cloudless mosaics (CC BY 4.0, **you must credit it in the description**) or NASA Blue Marble. Borders from Natural Earth or official open data.
   - Export per-frame screen positions of named lon/lat points ("anchors"), so overlays stick to the map.
2. **Overlay layer (Remotion / React):** flag characters with faces and moods, speech bubbles, props (coins, treaties, stamps, ships), year counters, one-word captions with key words highlighted. Overlays read the anchor file so a flag stands *on* its country.
3. Mix the voice + SFX + music, normalise to **-14 LUFS**, and mux.

## Rules
- **Payoff visual in the first second.** Start already zoomed on the weird thing, not on a globe.
- **Every country mentioned gets its flag on screen.**
- **Every sound matches a visible action on that exact frame. No sound used twice.** Trim looping sounds to the animation length.
- **Loop:** the last frame matches the first. End the last shot at voice length + tail, or the final frames go black.
- **Neutrality:** disputed territories are shown as disputed. Never fill a disputed region as one country's land. No real-person likeness.
- **Facts:** every claim, number and date in `facts.md` with a source. Drop anything sources disagree on.
- Check for an existing workspace folder with the same name before starting, so you never overwrite an old video.

## Map gotchas
- Plates (map images) must be much bigger than the 9:16 camera view, or the edges show when the camera rotates. Height ≥ ~1.8× the view width.
- Coastlines from world datasets are ~1 km off at city zoom. Use a land/water mask from the imagery for close-ups.
- Countries crossing the 180° line (Russia, USA/Alaska) smear across the map unless you unwrap longitudes.
- Build big map plates one at a time (they are slow and memory-heavy). Render frames in parallel.

## Swarm split (about 45 min per video)
| Agent | Job |
|---|---|
| Map | plates, camera path, fills, anchors |
| Overlays | flag characters, props, captions in Remotion |
| Audio + publish | voices, unique SFX from the events list, mix, title/description/credits |
Main agent: script, facts, timeline, reviewing frames.
