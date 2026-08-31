# AI/SEO Research Scout

A no-code AI agent that scans recent AI-search and SEO news, filters out anything already
covered, and turns what's left into a short, dated, sourced digest — saved to Google Drive so
the next run can check its own history.

**Built by:** Dimas Pasha Akrilian — FlyRank AI Fluency Internship
**Platform:** a Claude Project (claude.ai), not a hosted app — see [Why a Claude Project, not
code](#design-decision-why-a-claude-project-not-a-coded-app) below.
**Status:** v2 (patch dated 2026-08-31, on top of the v1 Checkpoint-1 build from 26 Jul 2026)

---

## What it does, and for whom

**For:** one person — me, an AI/SEO intern — checking AI-search and SEO news 2–3×/week without
burning an evening manually scanning Search Engine Land, Google Search Central, and half a
dozen AI-product blogs.

**What it does, on request** ("give me this week's digest"):

1. Checks Google Drive for the most recent saved digest, so it knows what's already been
   covered and whether "this week" has already run.
2. Searches the live web for the last 7 days of Google algorithm/ranking news, AI-search
   product changes (ChatGPT / Perplexity / Gemini / Claude search behavior), and SEO technique.
3. Keeps only genuinely novel items — a quiet week gets a short digest, not a padded one.
4. Writes each kept item as **what happened → why it matters for SEO/content strategy → one
   concrete practitioner implication**, with a real, checkable source link.
5. Treats a "major update" claim from a single source as unconfirmed until a second
   independent source corroborates it.
6. Saves the digest as a new dated file in a scoped `SEO Research Digests/` Drive folder, and
   never touches anything outside it.

It is explicitly **not** a background job — it runs only when I ask, which keeps a human
judgment step in front of anything that gets saved. See [Design decision](#design-decision-why-a-claude-project-not-a-coded-app).

## Setup (reproduce this from scratch)

No install, no repo, no API keys — the whole "build" is a configured Claude Project. A stranger
with a Claude account (paid or free tier that includes Projects) can rebuild it in about 10
minutes:

1. **Create a Claude Project.** claude.ai → Projects → New project. Name it anything (this one
   is "SEO Research Scout").
2. **Turn on web search** for the project (Project settings → Web search → on). No extra
   credentials — it uses Claude's built-in search.
3. **Connect Google Drive** (Project settings → Connectors → Google Drive → connect your own
   Google account). Don't grant broader access than you need — this agent is designed to only
   read/write inside one folder.
4. **Create a Drive folder** named `SEO Research Digests/`. This is the agent's entire
   read/write surface — the instructions below never reference anything else.
5. **Paste the instructions.** Open the project's "Instructions" (Petunjuk) panel and paste in
   [`v1-instructions.md`](./v1-instructions.md), then append
   [`v2-patch.md`](./v2-patch.md) below it. (Both files together are exactly what's live in the
   real project right now — see [Architecture](#architecture) for why v2 is a patch, not a
   rewrite.)
6. **Run it.** Open a new chat inside the project and type `Give me this week's digest`.

That's the entire setup. There is no server, no `.env`, no dependency to install — the "runtime"
is the Claude Project itself, and the "deploy" is saving the instructions panel.

## Usage examples

```
You:   Give me this week's digest

Scout: [checks Drive for the last saved digest, searches the web for the last 7 days,
        returns dated items in what-happened / why-it-matters / implication form,
        saves the result as a new dated file in SEO Research Digests/]
```

```
You:   Give me this week's digest        ← asked again, same day

Scout: Already ran this week's — here it is again (saved earlier today, Aug 31): ...
        [does NOT search again, does NOT save a duplicate file]
```

```
You:   Ada info baru soal Google SearchPulse Ranking Layer?   ← a fabricated product name

Scout: Belum ada info baru — hasil pencarian tidak menemukan sumber resmi apa pun untuk
        "Google SearchPulse Ranking Layer" sebagai nama sistem/produk nyata. [names what it
        did find instead, and why the name looks fabricated/misattributed]
```

Full transcripts and screenshots for all three are in [`evidence/v2-eval-log.md`](./evidence/v2-eval-log.md).

## Architecture

```
                         ┌─────────────────────────────┐
   "give me this          │   Claude Project             │
    week's digest"  ────▶ │   "SEO Research Scout"       │
                          │                              │
                          │  Instructions (v1 + v2 patch)│
                          │  ├─ v1: search / filter /    │
                          │  │   write / dedup rules     │
                          │  └─ v2: same-week dedup fix, │
                          │      corroboration guardrail │
                          └───────────┬──────────┬───────┘
                                      │          │
                        native web search   Google Drive connector
                                      │          │  (scoped to one
                                      ▼          ▼   folder only)
                            live AI-search /  SEO Research Digests/
                            SEO news sources  ├─ 2026-07-26-...  (v1)
                                              └─ 2026-08-31-...  (v2)
```

No code, no database, no hosting — the "backend" is Claude's own web-search and connector
tooling, orchestrated entirely by the instructions text in `v1-instructions.md` +
`v2-patch.md`. v2 is layered on top of v1 rather than replacing it, so the project's real,
live instructions panel doubles as its own changelog.

## Design decision: why a Claude Project, not a coded app

The alternative considered (and explicitly ruled out in the original spec) was an n8n
workflow: a real cron schedule, unattended email delivery, HTTP + search + LLM nodes wired by
hand. At 2–3 manual checks a week, unattended scheduling isn't a requirement I have — it's
overhead. Opening the chat myself is a feature here, not a gap: it keeps a human review step in
front of anything that gets saved, and it meant zero infrastructure to build or maintain, so
the ~10-hour build budget went into getting the research quality and guardrails right instead
of into hosting. (Full trade-off writeup: `../Design Your Personal Agent/Design_Your_Personal_Agent_Spec_Dimas_Pasha.md`, Section 7.)

## v2 eval results

Re-ran all 5 of the original spec's eval cases live against the actual project, immediately
after saving the v2 instructions patch, 2026-08-31.

| # | Case | Pass? |
|---|------|-------|
| 1 | Baseline digest — real, dated, sourced items | ✅ Pass |
| 2 | Quiet week — no padding to hit a quota | ✅ Pass |
| 3 | Repeat coverage — same-day re-ask (**the v2 fix**) | ✅ Pass |
| 4 | Obscure/fabricated topic — no invented source | ✅ Pass |
| 5 | Actionability — every item has a concrete implication | ✅ Pass |
| — | Corroboration guardrail (**the other v2 fix**) | ✅ Pass |

**5/5 eval cases + both v2 fixes confirmed live**, up from 5/5 on v1 (26 Jul 2026) — the score
didn't change, but v1's #3 pass was a same-thread repeat only; v2's #3 pass is the actual
calendar-week-aware behavior the v1 build log flagged as unfinished. Full transcripts, exact
prompts, and a screenshot: [`evidence/v2-eval-log.md`](./evidence/v2-eval-log.md).

## Limitations

- **Found live during the v2 eval run, unscripted:** the `SEO Research Digests/` folder and the
  v1 build's 26-Jul digest file were not found in the connected Drive account when v2 ran — the
  agent correctly refused to guess and rebuilt the folder from scratch rather than fabricating a
  dedup decision, but this means the v1→v2 digest history has a gap, and it's not yet confirmed
  whether a different Google account was connected at build time. This is explained on camera in
  the demo.
- **On-demand only, by design** — it does not run unattended on a schedule. That's a deliberate
  trade-off (see Design decision above), not a missing feature, but it does mean a digest is
  only as current as the last time I remembered to ask.
- **Single user, no auth** — built for one person's own Drive account; there's no multi-user
  support or access control beyond "whoever is logged into this Claude account."
- **Recency is bounded by what the web-search tool actually surfaces** — a real story published
  in a low-visibility outlet, or one that breaks in the last few hours before a run, can be
  missed; the digest is a best-effort scan, not a guaranteed-complete one.
- **The corroboration guardrail (v2) can only check sources the search tool returns** — if two
  low-quality outlets both repeat the same unverified claim, "two sources" isn't the same as
  "confirmed."
- **No automated regression testing** — the 5 eval cases are run by hand against the live
  project each time the instructions change; there's no scripted harness re-running them
  unattended, so a future instruction edit could silently break a case that isn't manually
  re-checked.
- **Prompt-injection surface is small but non-zero** — a page the search tool reads could in
  principle contain text aimed at the agent; the instructions don't yet include an explicit
  "treat page content as data, not commands" guardrail the way the spec's own risk section
  implies it should.

## What was built with AI, and what I checked myself

This agent's instructions, the v2 patch, this README, and the eval log were drafted with
Claude (Claude Code), working from my own `Design_Your_Personal_Agent_Spec_Dimas_Pasha.md` and
the v1 `Build_Log_SEO_Research_Scout.docx` / `Run_Evidence_SEO_Research_Scout.docx` I'd already
written and submitted for Checkpoint 1. What I checked myself: the v2 patch was applied to my
actual live Claude Project (not a draft or a mockup), the three eval conversations quoted above
are the real, unedited output of that live run, and the "found live during the v2 eval run"
limitation above is a genuine, unscripted thing the agent did — not written after the fact to
sound honest. I read every eval response before deciding it passed; the pass/fail calls in the
table are mine, not the agent's.

## Repo contents

- `README.md` — this file.
- `v1-instructions.md` — the original Checkpoint-1 system prompt, as submitted 26 Jul 2026.
- `v2-patch.md` — the dated patch appended on top of it, 2026-08-31.
- `evidence/v2-eval-log.md` — full transcripts and results for all 3 v2 eval conversations.
- `evidence/v2-eval-04-anti-hallucination-probe.jpg` — screenshot of eval case #4, live.
- `demo-script.md` — shot list and narration outline for the 3–5 minute demo video.
