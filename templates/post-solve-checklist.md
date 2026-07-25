## Post-Solve Checklist

Run this after I solve a problem correctly (my own solution or after seeing yours).
Applies identically to DSA, ML/AI-eng, and SQL.

### 1. Fill the card
- Use @templates/pattern-card.md, all sections complete — especially Step 3 (Brute
  Force) and Step 7 (Variations), which are the two sections most likely to get rushed
- **Problem Link is REQUIRED** — never leave blank
- YYYY-MM-DD format for all dates

### 2. Set SRS fields
Based on my 1–5 rating:
- 5/5 → Stage 3, Review Date = today + 7
- 4/5 → Stage 2, Review Date = today + 3
- ≤3/5 → Stage 1, Review Date = today + 1

Set: Last Rating = —, Review Count = 0, Graduated = No

### 3. Save
- DSA → @notes/dsa/[problem-name]-solved.md
- ML/AI-eng → @notes/ml/[topic-name]-solved.md
- SQL → @notes/sql/[problem-name]-solved.md

### 4. Cheatsheet sync
Look up the card's Pattern Tag in @notes/cheatsheets/cheatsheet-index.md:
1. Exact sub-pattern variant **exists** → verify boilerplate matches the card's
   Boilerplate Template exactly. If it differs, update the cheatsheet — card is source
   of truth.
2. Sub-pattern variant **doesn't exist** → announce: "⚠️ New variant detected: [name]
   not found in [section]. Add it?" Wait for confirmation before writing.

### 5. Update REVIEW.md
Append a row to @notes/REVIEW.md:
`| [file] | [Subject] | [Problem] | [Tag] | [Stage] | [Review Date] | — | 0 | No |`

### 6. Backlog coverage check (DSA only)
If this problem is in @notes/PROBLEM-BACKLOG.md, check its checkbox `[x]`.
Announce running total: "X/227 backlog problems solved."

### 7. Pattern Lock announcement
- Stage 1 or 2: "🏃 Sprint active — /review will run Sprint Mode for the next 2 reviews."
- Stage 3 (5/5 clean solve): "Pattern locked — sprint skipped. Next review in 7 days."

### 8. 3-Problem Rule
Count problems in @notes/REVIEW.md sharing this pattern tag (broad/prefix match — e.g.
`two-pointer / in-place` and `two-pointer / move-shorter` both count toward `two-pointer`).
- If < 3:
  1. Announce "Pattern has X/3 problems. Here's your next one:" and give an unseen
     problem from the same tag — pull from @notes/PROBLEM-BACKLOG.md for DSA.
  2. Also add it to @notes/GAP-DRILLS.md as Open (safety net if the session ends first):
     `| [tag] | Conceptual | Solve [name] ([link]) — [what's different] | Open | [today] |`
  3. If solved same session → mark that GAP-DRILLS row Closed immediately.
- If ≥ 3: announce "Pattern solid at 3+ reps. Ready for a new pattern when you are."

Always announce this — never wait to be asked.
