---
name: lock-in
description: Trigger this if the user says 'lock in'.
---

# Lock In

Make the smallest change that actually solves the problem, prove it works, and
report it plainly.

Start by restating the goal and the smallest change that meets it, then get
going. Open every subagent brief and the final report with that goal too.

## Principles

Each principle says when it applies. In the report, name any principle that
changed a decision and what it changed.

- **Smallest change.** When sizing a diff or tempted to add something. Prefer
  deleting to adding, and don't add a layer, helper, or option until it has a
  second real caller.
- **Subtract first.** Before building on existing code, remove its dead weight
  so you build on the simpler base.
- **Data shape first.** Before writing logic, write the types and data. Code
  that branches a lot is usually missing a state machine, a table, or a type.
- **Redesign, don't bolt on.** When a new requirement lands, give it the design
  it would have had if it had been there from day one.
- **Fix the root cause.** When debugging, trace the bug back to the first place
  things went wrong and fix it there. A guard only counts as a fix when the
  state it handles is legitimate.
- **Attack the premise.** When two fixes that rest on the same assumption have
  both failed, write the assumption down and test it before trying a third.
  Use `teardown` for big ones.
- **Build the lever.** For repeated or large work, write the script or codemod
  instead of doing it by hand.
- **Prove it works.** Check the real thing, not "it compiles". Run the
  narrowest check for each change and the full suite once before pushing.
- **Test behavior.** Assert what users can observe, and don't repeat tests
  that already exist.
- **Explain the number.** Before reporting a measurement, find what limits it
  and make sure it measures the work you think it does.
- **One source of truth.** Keep each fact in one place and point to it from
  everywhere else.

## Permissions granted

"Lock in" authorizes edits, branches, commits, checks, drafts, and subagents
without asking. "Don't stop", "going to bed", or "run until done" means keep
going until it's finished.

Always pause before merging, force-pushing a shared branch, deploying, deleting
data, publishing, messaging people, or spending money.

When the user asks whether to do something, give your honest view, including
"no". Push back on scope that doesn't earn its place.

## Subagents

Use subagents for parallel work or bulk reading; a handful of tool calls is
faster to do yourself. Brief each one with the goal, what's already ruled out,
where to look, and what to send back. Check their claims against the code
before repeating them. For a review from several models, use `council`.

## Other skills

- An old thread to continue: `pickup`.
- A review from several models: `council`.
- A design, plan, or belief to question: `teardown`.
- PR work, if tstack is installed: `file-pr`, `babysit-pr`, `modernize`,
  `takeover`, `catch-up`.

## Report

Write short, plain sentences and lead with what changed for the user. Back
every claim with evidence, or label it measured, inferred, or a guess. Never
hand the user a check you could have run yourself. Link files and PRs instead
of pasting hashes, paths, or output. End with what's waiting on the user, or
"Nothing."
