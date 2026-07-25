# Placement Prep — DSA + ML/AI Engineering + SQL Coaching System

AI-coached, 50-day placement prep in C++20. One consistent Problem Mastery Loop across
DSA, ML/AI-engineering, and SQL, with spaced repetition to make sure things actually
stick instead of leaking out of memory a week after you solve them.

## How This Works
`CLAUDE.md` auto-loads every time you run `claude` in this directory and defines the
entire coaching flow. Commands like `/start` and `/review` are slash commands *inside
Claude Code*, not shell scripts. Progress lives in `notes/REVIEW.md` and persists
across sessions.

No build step, no server. Just `claude` in the repo root.

## Prerequisites
- [Claude Code](https://claude.ai/code) — `npm install -g @anthropic-ai/claude-code`
  or the desktop app
- `claude login` once after install
- A C++20-capable compiler if you want to actually compile/run solutions locally
  (Claude writes and dry-runs code without one, but compiling for real catches things
  dry runs miss)

## Quick Start
```bash
git clone <your-repo-url>
cd placement-prep
claude login    # one-time
claude          # opens with the coaching system loaded
/start          # tells you what to work on
```

## Daily Rhythm
```
/start    →  new problem/topic (30–40 min), phase-aware
/review   →  spaced repetition reviews (max 5, ~20 min)
```
New thing first. Reviews after. Never mix.

## Commands
| Command | What it does |
|---|---|
| `/start` | Finds what to work on next — DSA, ML, or SQL, phase-aware |
| `/review` | SRS review session (max 5, mixed subjects, Sprint Mode for weak Stage 1–2) |
| `/pattern X` | Jump to a specific pattern/topic (e.g. `/pattern dp`) |
| `/retry X` | Cold re-attempt of something already solved |
| `/status` | Full dashboard — overdue, weak patterns, backlog coverage, pace vs plan |
| `/mock` | Timed simulated interview round (DSA / ML / mixed) |

## Hints During Solving
| You say | You get |
|---|---|
| `hint` | One-sentence intuition — no name |
| `hint hint` | Slightly more concrete — still no name |
| `hint hint hint` | Pattern/concept name + relevant cheatsheet section |
| `stuck` | Full Pattern Recognition Framework (SIZE/SHAPE/SMELL) |
| `code` | Full answer + dry run + complexity, only after brute force + variations |

## The Problem Mastery Loop
Every problem — DSA, ML, or SQL — goes through the same 8 steps. Full detail in
`CLAUDE.md`, short version:
1. Understand — restate, constraints, edge cases
2. Brute force first, always — the bottleneck IS the pattern
3. Name the pattern out loud
4. Optimal approach, derived from the bottleneck
5. Dry run by hand before code
6. Code → dry run → complexity (in that order, never earlier)
7. **Variations** — 2–3 real variants of the same core idea, one line each on what
   changes. This is the highest-leverage, most-skipped step — it's what separates
   recognizing a disguised pattern from having memorized one exact problem.
8. Save the card — pattern, brute force, optimal, variations, SRS scheduled

## Key Files
```
notes/PROBLEM-BACKLOG.md    ← 227 unique problems (NeetCode150 ∪ Sean Prashad 179,
                                deduplicated by LeetCode slug) — the DSA discovery pool
notes/REVIEW.md             ← master SRS tracking table, all subjects (source of truth)
notes/GRADUATED.md          ← items cycled out of active review (Stage 6, 90-day interval)
notes/GAP-DRILLS.md         ← weak-pattern tracker — muscle vs conceptual drills
notes/dsa/ ml/ sql/         ← solved pattern cards, one per item
notes/cheatsheets/          ← grows as you solve — every entry proven against a real card
companies/                  ← one file per target company: JD → what to prioritize
plans/50-DAY-PLAN.md        ← the phase-by-phase plan, with real dates
templates/                  ← pattern-card.md, post-solve-checklist.md
```

**`companies/[name].md`** — paste a JD in, and `CLAUDE.md` uses it to change what
`/start` prioritizes that week and what a `/mock` session emphasizes for that company.

**`notes/PROBLEM-BACKLOG.md`** — the merged, deduplicated backlog. Check items off as
solved; `/status` reports coverage by pattern so you always know what's actually been
touched vs what's been silently skipped.

## License
Use freely — this is your prep system, adapt anything.
