Load @.claude/skills/srs-revision-coach/SKILL.md for interval calculations and mode
assignment.

Then run a revision session over @notes/ (all three subjects together, one queue):

## Step 1 — Setup
Ask: "Done a new problem/topic today? (Recommended: do one first before reviews.)"
Ask: "How much time do you have? (minutes)"
Read @notes/REVIEW.md and @notes/GAP-DRILLS.md.
If GAP-DRILLS.md has open gaps, show them before the session plan.
- Column order: Subject | Pattern | Type | Drill | Link | Status
Flag any row missing required fields before proceeding.

## Step 2 — Build Queue
Hard cap: 5 items per session, across all subjects combined. No exceptions.
Priority order:
1. Blank rating (Full mode)
2. Weak rating (Full mode)
3. Overdue 3+ days (force Blitz — see Overdue Triage in REFERENCE.md)
4. Overdue 1–2 days (normal mode assignment)
5. Due today (normal mode assignment)
Max 2 per pattern tag, and try to mix subjects rather than 5 DSA in a row — revision
that jumps between DSA/ML/SQL mirrors how a real interview loop actually feels.
If more than 5 qualify, lowest-priority stay for next session — do NOT change their
Review Date to defer them.

## Step 3 — Session Plan
Show before starting:
```
⏱ [N] min — [date]

#  Subject  Item              Stage  Mode   Reason
1  DSA      Two Sum           2      Full   Blank
2  SQL      Rank Employees    3      Blitz  Overdue 4d
3  ML       Attention Mech    5      Blitz  Stage 5+

Remaining due: X more — next session.
```
Ask: "Ready? Starting with #1."

## Step 4 — Per Item
Load the card before starting each item.
Run mode per @.claude/skills/srs-revision-coach/REFERENCE.md exactly.
Apply Variation Injection (from SKILL.md) for any DSA/SQL card at Stage 4+.

After every item output:
```
Rating: [✅/🟡/🔴/❌]
✅ Got: ...  ❌ Missed: ...
Next review: YYYY-MM-DD (Stage X → Y)
Updated: @notes/[subject]/[file]-solved.md and @notes/REVIEW.md
📄 Card: @notes/[subject]/[file]-solved.md — say "move on" to continue.
```
Wait for "move on" before the next item.

## Initial Stage for Newly Solved Items
Set on first solve (not a review) based on the 1–5 rating:
- 5/5 → Stage 3, next review +7 days
- 4/5 → Stage 2, next review +3 days
- 3/5 and below → Stage 1, next review +1 day

Graduation: Stage hits 6 with Strong → append to @notes/GRADUATED.md:
`name | subject | tag | date | next ping +90 days`

## Step 5 — Session Summary
```
📊 Session Summary
✅ Strong: ...  🟡 Okay: ...  🔴 Weak: ...  ❌ Blank: ...
🎓 Graduated: ...
Weakest pattern this week: ...
Next session: YYYY-MM-DD — N items due
```

Then for every Weak or Blank, classify and log to GAP-DRILLS.md:
- **Muscle** (right approach, fumbled the same mechanic again) → prescribe a specific
  cold-write drill. No extra problems.
- **Conceptual** (wrong approach or missed the core insight) → after reviews, give up to
  2 fresh items from the same tag (Full mode, no hints unless asked). Strong = closed.
  Still weak after 2 → defer to tomorrow.
- When in doubt → Conceptual.
- Update GAP-DRILLS.md: add row on new gap, mark Closed when mastered, purge Closed rows
  older than 7 days.
