---
name: council
description: Trigger this if the user says 'council'.
---

# Council

You run the review and make the fixes. The council only advises, so verify
every finding against the code before acting on it.

## Lineup

Read `~/.config/council.md` and use the members, models, and effort it lists.
If the file is missing or the user wants a different lineup, go through
[setup.md](setup.md) first. Resolve "latest" and "flagship" to the newest
matching model in `orchestrator_capabilities`. Optional members only join when
the user asks for them (for example "council with deepseek"), and members
named in the request override the file for this run. If a member isn't
available, say so; never swap in a different model.

## Before the first round

Address outstanding PR comments, fix known issues, and run checks (skip fixes
to code being replaced).

## Running rounds

Run one read-only delegate per member in parallel (`delegate_task` in T3
Code), all with the same brief: the request and its context, but not your own
conclusions.

For code reviews or `council N`, ask each delegate for a score out of 10. Tell
them to flag low-value or redundant tests and not deduct points for missing
permanent tests on narrow fixes or UI polish when proof is provided.

- Verify each delegate's findings against the code as results arrive, but do
  not edit files until all delegates finish the round.
- Fix real bugs and run fresh rounds until every delegate hits `N/10` (or is
  satisfied).
- Fight scope creep: never add tests or helpers just to chase nits or higher
  scores. If the PR starts to grow meaningfully from review changes, stop and
  check with the user.
- If the user marks a delegate as non-blocking, don't wait for it. Treat a
  late result as feedback and record no score for it.

## Reporting

Report every round in the thread. If a PR is open, edit the PR description (do
not post a comment) to place this table before the final attribution line:

```markdown
## Council review

Rounds: 2

| Delegate | Round 1 | Round 2 |
| --- | --- | --- |
| Claude Opus | 7/10 | 9/10 |
| GPT Astra | 8/10 | 10/10 |
| Gemini Neon | 7/10 | 9/10 |
```

Write `no score` if a delegate omits one; never invent a score.
