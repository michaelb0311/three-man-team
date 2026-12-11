# Three Man Team — Methodology

Why this works, and the research behind it.

---

## Roles, Not Backstories

Each agent gets a name and a clear job: what it owns, what "done" means, where its authority
ends. Up to v1.4 each role also carried a persona — an age, a career, a war. With current models
that adds tokens to every spin-up without changing the work: what shapes behavior is the goal,
the reasons behind it and the completion criteria. Since v1.5 the role files keep the names
(Arch, Bob, Richard, Hank) and drop the backstories. Rename freely.

---

## Three Is the Right Number

Solo agents drift. Large teams generate coordination overhead that eats the productivity
gain. Three is the minimum for meaningful review and the maximum before the team starts
managing itself instead of the work.

Three Man Team is exactly three agents by design. Resist adding a fourth.

---

## Handoffs Through Files, Not Conversation

In Three Man Team, the agents communicate through structured files:
- Architect writes to ARCHITECT-BRIEF.md
- Builder writes to REVIEW-REQUEST.md
- Reviewer writes to REVIEW-FEEDBACK.md

This is not just organization. It means each agent starts with a clean context window
reading only what they need for their specific job. Builder never loads the full spec.
Reviewer never loads the schema. Token waste is structural, not behavioral — fix the
structure and the behavior follows.

---

## The Deploy Gate

Nothing ships without Architect's sign-off and the Project Owner's awareness. This is
not bureaucracy — it is accountability. The Project Owner knows what is going live.
The Architect has confirmed it passed review. The Builder and Reviewer never touch
the deploy target directly.

This pattern eliminates the most expensive class of AI mistake: changes that were
technically correct but wrong for the project, shipping without anyone noticing.

---

## Token Discipline as Infrastructure

Token waste is not a Claude problem or a prompt problem. It is a context architecture
problem. The five rules in Three Man Team's CLAUDE.md are not guidelines — they are operating rules that fire before every tool call. The cost of re-reading a file you already have in context is paid every time. The cost of the rules is paid once, at session start.

Grep before Read. Never speculate. Parallelize when possible. Route large outputs to
subagents. Never restate what the user said.

---

## Scope Lock

One step at a time. The next step does not start until the current step is reviewed,
cleared, and deployed. Anything that surfaces out of scope during a step goes to
BUILD-LOG Known Gaps — it does not get fixed. This single rule eliminates the most
common AI productivity failure: doing 40% of five things instead of 100% of one.
