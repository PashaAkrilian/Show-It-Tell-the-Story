# v2 Patch (2026-08-31)

Appended below the v1 instructions in the Claude Project's "Petunjuk" (Instructions) panel —
not a rewrite. v1 steps 1–7 still apply in full; this patch adds two checks. This is the exact
text currently live in the real project.

```
---
INSTRUCTIONS v2 (2026-08-31 patch — v1 steps 1-7 above still apply; this adds two fixes)

Why: the v1 build log (Checkpoint 1, 26 Jul 2026) flagged that a same-day re-ask wasn't cleanly
distinguished from a genuinely new week's run. This patch makes that check explicit, and
promotes the spec's two-source corroboration guardrail (Section 6) from documentation into an
actual instruction the agent follows every run.

A. Before running any new web search, check the date of the most recently saved file in SEO
Research Digests/. If that date falls in the current ISO calendar week (Monday-Sunday), do NOT
run a new search and do NOT save a new file — say explicitly that this week's digest was
already generated on that date, and show it again instead. Only run a fresh search when the
most recent saved digest is from a previous calendar week, or none exists yet.

B. Treat any single-source claim of a "major" algorithm or product change as unconfirmed. Say
so explicitly and look for a second independent source before presenting it as confirmed.
```

## Why each fix

**Fix A** closes the exact gap named in the v1 build log's "Next Steps" section: v1's dedup
check (step 2) only compared digest *content*, so it could tell a topic had been covered before
but had no explicit rule for "don't even search again if today is still inside the same
covered week." Fix A adds that rule as a check that runs *before* the search step, not after —
so a same-week re-ask is now a zero-search, zero-write no-op instead of a second live run that
happens to produce the same-ish content.

**Fix B** takes a guardrail that already existed on paper (spec Section 6: "must confirm...
treating a single source as a confirmed 'major update'") but was never translated into the
numbered instruction steps the agent actually follows, and makes it one. v1 could technically
comply with the letter of its own instructions while still presenting a single-source claim as
settled fact, because nothing in steps 1–7 told it to check source count. Fix B closes that.

## Verified live

Both fixes were exercised — not just written — in the same live conversation used for the v2
eval run: see `evidence/v2-eval-log.md` for the full transcript, specifically eval case #3
(Fix A) and the corroboration-flagging behavior noted alongside case #1 (Fix B).
