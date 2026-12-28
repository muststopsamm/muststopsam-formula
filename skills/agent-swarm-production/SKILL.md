---
name: agent-swarm-production
description: Split a video (or any big creative build) across parallel Claude Code agents with clear ownership, file-based coordination, a single render manager and a QA loop. Use when one episode has many shots/parts and speed matters.
---

# Agent swarm production

More agents speed up WRITING (sets, shots, sound, overlays) — not RENDERING on one machine. Design for that.

## Roles (typical 8)
| Agent | Owns |
|---|---|
| A | look + world + hero modules (FIRST, ~15 min), then opening + ending shots |
| B–E | 1–3 shots each (acts_b … acts_e) |
| F | compositing: grade, captions, labels |
| G | sound: SFX from events files, music, mux, upload text |
| H | render manager: the ONLY one running full renders |
| You (main) | plan.md, script, timeline, reviewing frames, sending fixes |

## Coordination through files (no chat needed)
- `plan.md` — look, format rules, shot table with owner + timing, render policy. Every agent reads it first.
- `hero.ready` — shared modules are final; others test against stubs until it exists.
- `acts_x.done` — a shot is final → render manager queues its frames.
- `acts_x.rerender` with `f0 f1` lines — small fix → only those frames re-render.
- `events_x.json` — `{t, what}` for every visible action → sound agent places one unique sound each.

## Render manager rules
- Max N concurrent renders (3 on a laptop); drop to 2 if swap/load spike.
- 120 s debounce: wait until a file stops changing before rendering it.
- Shared-module change ⇒ full re-render; act change ⇒ that shot; `.rerender` ⇒ only those frames.
- Contact-sheet new frames and report problems (black frames, missing objects, blown whites).

## Main agent's QA loop
1. Look at every agent's test stills before rendering (a contact sheet, not one image).
2. Send precise fixes ("frames 85–143: interior overexposed, dim lights to 0.4× when inside").
3. Relay cross-agent impacts (one shot adds a part → everyone after it must show it; put it in the hero module).
4. After the mux: 20-frame contact sheet, loudness check, watch it, then deliver.

## Pitfalls we hit
- Too many renders at once → swap full, machine crawls. Cap it.
- One agent killing another's process. Only the manager starts/stops renders.
- Loop seam breaking because the opening shot changed after the ending rendered. Freeze, then render the seam last.
- Muxing before all events files existed → sounds on wrong moments. Gate the mux.
