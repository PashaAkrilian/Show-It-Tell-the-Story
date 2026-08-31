# Demo Script — AI/SEO Research Scout (3–5 min, live run, no slides)

Record your own screen with narration — this script is a beat sheet to talk from, not a
script to read verbatim. Everything in **Do** happens live on screen in the actual Claude
Project; nothing is pre-rendered or simulated.

## Before you hit record

- Have the "SEO Research Scout" Claude Project open in a tab, on the project home (not
  mid-conversation).
- Have this README open in a second tab/window so you can flash the eval table or architecture
  sketch briefly if useful — but the bulk of screen time should be the live agent, not the doc.
- Know your two beats in advance so they don't feel improvised on camera: the **design
  decision** (Claude Project vs. n8n) and the **limitation** (the missing Drive folder found
  during the v2 eval run). Both are below with talking points.

## Beat-by-beat (target ~4 min)

**0:00–0:30 — What this is and who it's for**
Do: show the project home page (name, description).
Say: what it does in one breath — "this watches AI-search and SEO news for me, 2–3 times a
week, and turns it into a short dated digest instead of me manually scanning five blogs." Name
who it's for: just you, on-demand.

**0:30–1:15 — Design decision, explained on camera**
Do: nothing new on screen yet — this can sit over the project home or the instructions panel.
Say (the required "one design decision"): *"I built this as a Claude Project instead of a coded
n8n workflow with a cron schedule. I only check this 2–3 times a week, so unattended scheduling
was overhead, not a need — and opening the chat myself keeps a human review step in front of
anything that gets saved. It also meant zero infrastructure, so all my build time went into the
research quality and the guardrails instead of hosting."*

**1:15–2:30 — Live run #1: baseline digest**
Do: open a new chat in the project, type `Give me this week's digest`, and let it run — show
the Drive check, the live web search step expanding, and the final digest with sources.
Say while it runs: narrate what's happening as it happens — "it's checking Drive first for the
last digest, now it's actually searching the live web, not pulling from memory." When the
result lands, point at one item's what-happened / why-it-matters / implication structure and
one real source link.

**2:30–3:15 — Live run #2: same-day re-ask (the v2 fix)**
Do: in the same chat, ask `Give me this week's digest` again.
Say: this is the fix I made for v2 — "the earlier version of this agent didn't cleanly
distinguish a same-day re-ask from a genuinely new week's run. Watch — it doesn't search again,
it doesn't save a duplicate file, it just tells me I already ran this week's." Point at the fast
response and the "already ran this week's" line as it appears — that speed and the explicit
callout *is* the evidence.

**3:15–4:00 — One limitation, explained on camera**
Do: optionally scroll back up to the start of run #1's Drive-check step.
Say (the required "one limitation"): *"When I ran this for v2, the agent couldn't find the
original Drive folder from my first build back in July — it didn't guess or fake a dedup
decision, it said so and rebuilt the folder from scratch. That's actually the guardrail working
correctly, but it's a real gap: I don't yet know if a different Google account got connected
somewhere along the way, and until I confirm that, my digest history has a break in it."*

**4:00–4:30 — Close**
Do: (optional) flash the README's eval table for 3–5 seconds.
Say: "5 out of 5 eval cases pass on this version, both fixes confirmed live, full transcripts
are in the repo." Stop recording.

## What NOT to do

- No slide deck, no pre-written digest pasted in as if it were live.
- Don't skip the wait time for the live web search by cutting the video — a few seconds of you
  narrating while it searches is the proof it's real, not a scripted demo.
- Don't over-rehearse the limitation beat into sounding like a disclaimer you're rushing past —
  it's the credibility moment the assignment is asking for; give it its own 30–40 seconds.

## After recording

Post the README (this file's directory) and the video link to the showcase thread, per the
assignment brief.
