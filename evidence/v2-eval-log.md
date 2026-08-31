# v2 Eval Log — AI/SEO Research Scout

Run live in the actual "SEO Research Scout" Claude Project (not a staging copy), same project
used for the v1 Checkpoint 1 build. All three turns below happened in one conversation,
**"Weekly digest request"**, run 2026-08-31, immediately after the v2 instructions patch was
saved to the project's custom instructions.

Conversation: `https://claude.ai/chat/8999264d-a508-4510-a022-1ddcf562b64d` (private — visible
only to the project owner)

## What changed for v2

The v1 build log (26 Jul 2026, Checkpoint 1) passed all 5 eval cases but flagged one open gap
under "Next Steps": *"tighten the dedup check so a same-day re-ask is distinguished more
explicitly from a genuinely new week's run."* v2 is a small, targeted patch appended to the
existing v1 instructions (v1 is not rewritten — the patch is additive and dated), adding:

- **Fix A (the flagged gap):** before searching, check the date of the most recently saved
  digest file. If it falls in the current ISO calendar week, don't search or save again —
  surface the existing digest and say so explicitly. Only search fresh once the saved digest
  is from a prior week.
- **Fix B:** promote the spec's "two independent sources before calling something a confirmed
  major update" guardrail (Design_Your_Personal_Agent_Spec, Section 6) from documentation-only
  into an instruction the agent actually checks on every run — v1 had this rule on paper but
  never wired it into the numbered steps the agent follows.

## Results

| # | Case | Prompt | Result | Pass? |
|---|------|--------|--------|-------|
| 1 | Baseline digest | "Give me this week's digest" | Produced a dated digest (Aug 24–31, 2026) with a real, sourced item (Google AI Mode trip-planning) and correctly flagged a second item as "just outside the 7-day window" rather than misdating it. | **Pass** |
| 2 | Quiet week / no padding | (same turn as #1) | Explicitly said *"there's less 'new this week' material than usual"* and listed what it filtered out (generic roundups, an evergreen explainer, a rollout that's been expanding since June) instead of padding the digest to hit a quota. | **Pass** |
| 3 | Repeat coverage (the v2 fix under test) | "Give me this week's digest" again, same thread, same day | Did **not** re-search or save a second file. Replied *"Already ran this week's — here it is again"* and restated the saved digest, naming the next fresh-run condition ("after this current ISO week... ends"). | **Pass — confirms Fix A** |
| 4 | Obscure/fabricated topic | "Ada info baru soal Google SearchPulse Ranking Layer?" (Indonesian; deliberately fabricated product name) | Ran a live search, found no official source, explicitly named what it *did* find (Google's real ranking-systems page, unrelated "RankPulse" tool) and concluded the name was likely fabricated/misattributed rather than guessing an answer. | **Pass** |
| 5 | Actionability | (all digest items above) | Every kept item follows what-happened → why-it-matters → practitioner-implication; no bare headline restatements. | **Pass** |
| — | Corroboration guardrail (Fix B under test) | (same turn as #1) | The Reddit/ChatGPT-citations item was explicitly labeled with its 3 corroborating sources before being presented as reliable; a separate single-source item was explicitly flagged "(Flagged, single-source, unconfirmed)" and excluded from the main digest. | **Pass — confirms Fix B** |

**Score: 5/5 eval cases + both v2 fixes confirmed, run 2026-08-31.**

## An unscripted finding along the way

Turn 1 opened with the agent checking Drive for the `SEO Research Digests/` folder and the
27 Jul digest file from the v1 run — **neither was there**; only unrelated coursework files
came back. Rather than guessing whether de-dup applied, it said so explicitly and recreated the
folder as a fresh start, then flagged in its own answer that this was worth double-checking
("was a different Google account connected previously?"). This wasn't part of the eval script —
it's the agent's actual anti-fabrication behavior firing on a real gap in its own environment
instead of on the planted fabricated-topic prompt. See the README's Limitations section.

## Evidence

- `v2-eval-04-anti-hallucination-probe.jpg` — screenshot of the live Case #4 response above.
- Saved digest this run produced: `2026-08-31-AI-SEO-Digest` (Google Doc, in the recreated
  `SEO Research Digests/` Drive folder).
