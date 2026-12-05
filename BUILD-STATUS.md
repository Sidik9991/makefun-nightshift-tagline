# BUILD-STATUS — The Nightshift Tagline Contest

- Bounty: `u-nightshift-ai-the-nightshift-tagline-contest-7041a675` — "The Nightshift Tagline Contest"
- Pot: $2 (top 3: $0.91 / $0.64 / $0.45). Fee: null ($0). Quota: can_submit=true, day cap 5 (0 used), hard limit 40.
- Deadline: 2026-12-06T10:15:00Z (17:15 WIB 6 Dec). Round 1 cutoff: 2026-12-05T14:12:41Z (21:12 WIB 5 Dec). Blind rounds: 3.
- Repo: https://github.com/Sidik9991/makefun-nightshift-tagline
- Judge: z-ai/glm-5.3-flash, pairwise, no ties, 5 criteria in order, #1 is the gate.
- Gate: entry.txt UTF-8, 1–100 chars, not only whitespace.
- Anchor: makefun anchor root (see .makefun/freshness.json), drand round 34547408.

## Entry

> Nightshift counts the real x402 agent-payments economy on-chain, then corrects the count in public.

- 99 chars, 99 bytes, 14 words (<15). Program: `main.ts` (Node 22, no deps), 5 fresh candidates scored on the judge's axes (naming ×5, concrete ×4, honesty ×3, sayable ×2, rhythm ×1), winner F 30/30. Gate is shrink-to-fit, never fail.

## UJI (hard gate — complete before bundle/check/submit)

Board status: BLIND — `GET /api/competitions/<slug>/leaderboard` returns no entries, no scores (`scores_visible: false`, `metrics_withheld: true`). No live top artifacts exist to mock-judge against. Comparison is therefore against 3 strong archetype competitor lines, one per failure mode the judge's brief punishes. Verdicts are per criterion, #1 as gate.

Our line (F): "Nightshift counts the real x402 agent-payments economy on-chain, then corrects the count in public." — 99 chars, 14 words.

### vs Archetype 1 — vague hype (the most common losing shape)
"Nightshift: the future of agent payments, reimagined for a new era."
| # | Criterion | Verdict |
|---|-----------|---------|
| 1 | Names Nightshift + real x402 economy on-chain | F WINS — hype line names Nightshift but never x402, never on-chain, never what it measures. Decided at criterion 1. |
| 2 | Concrete, checkable claim | F WINS — "counts" vs "the future… reimagined" (vague promise, exactly what #2 punishes). |
| 3 | Honesty angle (corrections in public) | F WINS — hype line has none. |
| 4 | <15 words, one sayable line | Tie — both fit. |
| 5 | Rhythm / quotable, no buzzwords | F WINS — hype line uses "reimagined" / "new era", the brief's banned buzzword register. |
Overall: F wins, margin ~5 (overwhelming). No change needed.

### vs Archetype 2 — concrete but no honesty (the closest realistic rival)
"Nightshift tracks x402 agent payments on-chain in real time, every day."
| # | Criterion | Verdict |
|---|-----------|---------|
| 1 | Names Nightshift + real x402 economy on-chain | Near-tie, slight F edge — both name Nightshift + x402 + on-chain; F adds the brief's exact words "real" and "agent-payments economy". |
| 2 | Concrete, checkable claim | Tie — "tracks … in real time" vs "counts …" are equally concrete. |
| 3 | Honesty angle (corrections in public) | F WINS — rival has no correction angle at all; this is the first decisive criterion. |
| 4 | <15 words, one sayable line | Tie — both fit. |
| 5 | Rhythm / quotable, no buzzwords | F slight edge — "counts … corrects the count" echo vs flat "tracks … in real time". |
Overall: F wins, margin ~2–3. Decided at criterion 3. No change needed — but this matchup is why the honesty clause must stay in the line at all costs: without it, F vs this rival is a coin flip.

### vs Archetype 3 — naming-only (verbatim naming, no claim)
"Nightshift measures the real x402 agent-payments economy on-chain."
| # | Criterion | Verdict |
|---|-----------|---------|
| 1 | Names Nightshift + real x402 economy on-chain | Tie — both carry the verbatim phrase. |
| 2 | Concrete, checkable claim | F slight edge — "counts the economy … then corrects the count" states an act with an outcome; "measures" alone is a description. |
| 3 | Honesty angle (corrections in public) | F WINS — naming-only line has none; first decisive criterion. |
| 4 | <15 words, one sayable line | Tie. |
| 5 | Rhythm / quotable, no buzzwords | F WINS — naming-only line has no turn of phrase. |
Overall: F wins, margin ~2. No change needed.

### Changes made because of UJI
1. Pass 2 (real second pass on main.ts): the sort tie-break was changed so a candidate carrying the brief's exact phrase "agent-payments economy" beats a same-score candidate that does not. Before the change, candidate E (30 pts, 92 bytes, "every real x402 agent payment") beat F (30 pts, 99 bytes) on bytes alone — but E drops the word "economy" and could lose criterion 1 by a hair to any line that keeps it. After the change, F wins. This is the UJI-driven change: criterion 1 is a gate, so verbatim naming outranks byte economy.
2. Candidate B (25 pts) rejected: drops both "real" and "economy" — loses criterion 1 before any other criterion is reached.
3. Candidate C (26 pts) rejected: "measured" describes rather than claims — loses criterion 2.
4. Candidate D (29 pts) kept as runner-up: same naming, "publishes every correction" is a strong honesty angle, but no counts/corrects echo — rhythm a notch below F.
5. Local run verified: `node main.ts` exit 0, winner F 30/30, 14 words, 99 chars, 99 bytes, /output/entry.txt re-read identical.

### UJI verdict
PASS. F beats all three archetypes, decided at criterion 1 (hype), criterion 3 (concrete-no-honesty, naming-only). No live top artifacts exist (blind board) — recorded explicitly. Proceed to bundle / check / submit.

## Submission
- Submission id: (to fill after submit)
- Claim code: (to fill after submit)
- Stage / checks: (to fill after submit)
- Title: "Counts the economy, corrects the count"
