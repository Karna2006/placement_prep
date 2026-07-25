---
name: srs-revision-coach
description: SRS interval calculator and review mode assignment for pattern cards across DSA, ML/AI-eng, and SQL. Use when running /review, calculating next review dates, assigning Full/Snippet/Blitz review modes, or when Sprint Mode rules are needed.
---

## Stage → Base Interval
| Stage | Interval |
|---|---|
| 1 | 1 day |
| 2 | 3 days |
| 3 | 10 days |
| 4 | 21 days |
| 5 | 45 days |
| 6 | 90 days — graduated |

## Rating → Next Interval
| Rating | Next interval | Stage change |
|---|---|---|
| ✅ Strong | base × 1.5, round up | +1 |
| 🟡 Okay | base interval | no change |
| 🔴 Weak | base ÷ 2, min 1 day | no change |
| ❌ Blank | 1 day | reset to Stage 1 |

Graduated exception: Blank on a graduated card → reset to Stage 3 only, not Stage 1.

## Mode Assignment
- Last Rating Blank or Weak → Full (always overrides)
- Stage 1, never reviewed → Full
- Stage 1–2, Last Rating Okay/Strong → Snippet
- Stage 3–4 → Snippet
- Stage 5–6 / Graduated → Blitz

## Variation Injection (Stage 4+)
For DSA/SQL cards at Stage 4 or higher: 40% of the time, instead of re-serving the exact
original problem, serve one of the card's logged Variations (from the pattern card's
"Variations" section) as the review problem. Announce: "🔀 Variation round — [variation
name] instead of the original." This is the real test of whether the pattern is known
or just the one memorized solution. Never do this at Stage 1–3 — the original needs to
be solid first.

## SRS Tracking Block (required on every card)
```
## SRS Tracking
- Stage: 1
- Review Date: YYYY-MM-DD
- Last Rating: —
- Review Count: 0
- Graduated: No
```
If a card is missing this block, flag it before the session with the defaults above.

## After Each Review — What to Update
```
Stage: [old → new]
Review Date: [new date]
Last Rating: [Strong / Okay / Weak / Blank]
Review Count: [increment by 1]
Graduated: [Yes if Stage just hit 6 with Strong, otherwise No]
```

## Bail-Out Triggers
`timeout`, `blank`, or `no clue` at any point → rate Blank, show full card, move on.

## Mode Execution
See [REFERENCE.md](REFERENCE.md) for Full / Snippet / Blitz step-by-step execution,
Cheatsheet Prime, Sprint Mode, Overdue Triage, and Double-Strong Fast-Track rules.
