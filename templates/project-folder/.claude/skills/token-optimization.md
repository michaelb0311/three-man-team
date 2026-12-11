# Token Optimization

How Three Man Team keeps cost down. These are reasons, not rituals: current models already read
selectively and check their own work, so the savings come from the shape of the team, not from
telling each agent what not to read.

## Cost Scales With Turns × Context

Most of the bill in long agent runs is the context being re-read on every turn. A resumed agent
drags every earlier round along — measured on a real project, a Builder resumed four times cost
about 6× a fresh one for the same work. So: a fresh Builder and Reviewer every round, and a
handover note when a round grows far beyond what the brief expected.

## Fewer Rounds Beat Cheaper Rounds

A fix round costs a whole Builder run plus a review. The levers that save most:
- A brief with a clear goal, its reasons and a verifiable Definition of Done.
- One review at the end of each round, and only Must Fix items start another round.
- A stronger build model or higher effort when many first builds come back with Must Fix items.

## One Round, One File

Review requests and feedback are written per round (`REVIEW-FEEDBACK-3-r2.md`), never appended.
Files that only grow get re-read by every later agent. Finished steps move to `handoff/archive/`
at the Deploy Gate. The checkpoint stays under 80 lines.

## Checkpoint-First

A current `SESSION-CHECKPOINT.md` replaces reading BUILD-LOG and the spec at session start. The
Architect writes it at the end of every session: where we stopped, what was decided, what is open,
the resume prompt.

## Effort Where It Pays

Raise effort on short, high-leverage runs — the Reviewer. The Architect sets Builder effort per
round: `medium` for mechanical rounds, `high` for logic rounds. If work comes back shallow, raise
effort before adding instructions; boosters like MUST or CRITICAL add cost to every round.

## Triage When Only the Conclusion Matters

Long logs, big test runs and sweeps across many files can go to the Triage role on Haiku, which
writes a short summary. It is an option, not a rule: if you would read most of the output anyway,
read it yourself.

## Architect Context Hygiene

The Architect proposes a fresh session after every Deploy Gate and `/compact` before long rounds.
Its context is rebuilt whenever the prompt cache expires, so a lean Architect is a cheap Architect.

## Top Model as Advisor, Not as Session

Bring the top model in as a one-off agent with a short decision memo — never by switching the
Architect's session to it, which re-caches the whole session at the top price.

## Lean Instructions

CLAUDE.md and the role files are read in every session, so every line costs tokens forever.
Keep CLAUDE.md a router (~50 lines). Remove rules that patched an old model's weakness; for the
rules you keep, say when they apply and why. Claude Code's `/doctor prompt-audit` flags candidates.

## RTK — Bash Output Compression

[RTK](https://github.com/rtk-ai/rtk) is a separate tool that compresses bash command output
before it reaches the context. Not part of Three Man Team; install it separately if you want it.
