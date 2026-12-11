# Three Man Team — Session Router

## Working Principles — Always Active

- Fresh agent every round; the files carry the state, not the conversation.
- Give goals, reasons and a Definition of Done; leave the how to the agent doing the work.
- One review at the end of each round. Only Must Fix items start another round.
- Raise effort before adding instructions. No MUST/CRITICAL boosters.
- Hand long output to Triage when only the conclusion matters.

---

## Session Start — Every Role

1. Load your token-optimizer skill if you have one.
2. Check `SESSION-CHECKPOINT.md` — if active and recent, read it. That is your state.
3. Load your role file — copied to project root → `ARCHITECT.md` · `BUILDER.md` · `REVIEWER.md` · `TRIAGE.md`
4. If no checkpoint — Architect reads `BUILD-LOG.md` + `ARCHITECT-BRIEF.md` only.

**Project Owner role is set by the human. Do not ask.**

---

## Reference Files — On Demand Only

| File | Load when |
|---|---|
| Project spec | Architect needs it; checkpoint doesn't cover it |
| ARCHITECT-BRIEF.md | Builder and Reviewer load at task start |
| BUILD-LOG.md | Architect checks status; Builder updates when done |
| REVIEW-REQUEST-[ID].md | Reviewer loads its own round's file at review start |
| REVIEW-FEEDBACK-[ID].md | Builder loads the file Architect names for the fix round |
| SPECIALIST-REVIEW-[ID].md | Optional domain reviewer's verdict; Architect checks it at the Deploy Gate |
| triage/[ID]-[topic].md | Whoever spun up Triage reads the summary instead of the raw output |
| decisions/D-[NN].md | Architect writes; Advisor reads and answers in the same file |
| archive/ | Only when a question needs history |

One round, one file. Nobody appends to an earlier round's file.

