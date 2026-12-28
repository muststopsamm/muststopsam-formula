---
name: idea-vetting
description: Turn the user's own rough ideas into strong video topics by checking them against the research plan (hook strength, visual potential, overlap with competitors, verifiable facts). Use when the user brings topic ideas or asks "is this a good video?". Do NOT generate generic idea lists from nothing.
---

# Idea vetting (the human brings the spark, Claude sharpens it)

Why: asked cold, an AI suggests the same safe ideas it suggests to everyone. The user's taste + niche knowledge is the edge. Claude's job is to pressure-test and upgrade.

## Workflow
1. Ask the user for 3–10 raw ideas (a sentence each is fine), plus anything they've seen go viral recently.
2. Load `ACTION_PLAN.md` from the research step. If it doesn't exist, run the channel-research skill first.
3. Score each idea 1–5 on:
   - **Hook**: can line 1 be a question/claim people must hear answered? Can frame 0 show the payoff?
   - **Visual potential**: will something new and satisfying happen on screen every 3–5 s?
   - **Familiarity**: is the object/place recognisable (famous things outperform obscure ones)?
   - **Freshness**: have the top channels in the niche already done it? (search their lists)
   - **Verifiability**: can every claim be sourced? No source = no claim.
4. For the top 2–3: write the title (using the plan's formula), the spoken first line, the 5–6 story beats, and the planned ending.
5. Flag risks honestly: overlap with a past video, thin facts, sensitive topics, real-person likeness, brand logos.

## Rules
- Never present a generic list as "ideas for you". Offer to brainstorm only after the user's own list, and label it as a starting point.
- Verify facts with real sources before scripting; keep a `facts.md` with links. Drop any claim sources disagree on.
- If a topic was already covered by the user, say so before building — and suggest a different angle.
