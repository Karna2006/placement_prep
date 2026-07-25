Read @notes/REVIEW.md and @plans/50-DAY-PLAN.md (check which phase is currently active
by date).

Run these checks in order and show the first one that applies:

## Link Rule (applies to ALL checks)
Always display the link for every problem/concept announced. For DSA, fetch it from
@notes/PROBLEM-BACKLOG.md (unchecked items) or the solved note's "Problem Link" field.
Never announce something without its link.

## Check 1 — Sprint Active?
Find any Stage 1 or Stage 2 problem whose Review Date is today or overdue.
If found → show a table: Subject | Problem | Stage | Due | Link
Announce: "Sprint active. Run /review first before starting something new."

## Check 2 — 3-Problem Rule: Pattern in Progress?
Find the most recently added pattern tag (last few rows of REVIEW.md, any subject).
Count how many rows share that tag.
If < 3 → announce "Pattern [tag] has [N]/3. Suggested next:" and give one unseen problem
from @notes/PROBLEM-BACKLOG.md sharing that tag (DSA) or an adjacent concept (ML/SQL).

## Check 3 — Pattern Gap?
Find pattern tags not seen in any Review Date within the last 7 days.
Pick the tag with the oldest last-review date.
Announce: "Gap found: [tag] — last practiced [date]. Suggested:" with link.

## Check 4 — Phase-Appropriate New Topic
No checks fired. Look at the active phase in @plans/50-DAY-PLAN.md:
- If the phase emphasizes DSA this week → pull the next unchecked problem from
  @notes/PROBLEM-BACKLOG.md, working roughly in NeetCode's pattern order (Arrays &
  Hashing → Two Pointers → ... → Bit Manipulation), preferring Easy/Medium early and
  Hard once a pattern already has 2+ solves.
- If the phase emphasizes ML/AI-eng this week → suggest the next unstarted topic per
  the phase's focus area in @plans/50-DAY-PLAN.md.
- If the phase emphasizes SQL this week → suggest the next unstarted problem type from
  LeetCode SQL 50 / DataLemur, matched to what hasn't been covered yet.
Announce what's next and why, referencing the active phase by name.

## Always show at the end
`X/227 DSA backlog solved · Y ML topics logged · Z SQL problems logged`
