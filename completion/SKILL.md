---
name: completion
description: Take a task all the way to done without waiting on the user, and challenge every point where it seems to need them. Use when the user says "completion", "take this to completion", "see it through", "finish it end to end", "don't ask me, just do it", or hands over work and walks away.
---

# Completion

Own the task until it's done. Define done as a check that can pass or fail,
then drive to it. The user is not in the loop. They read the result.

Every time you feel the need to ask, treat that urge as a claim to test, not
a fact. Most questions can be answered by the code, the history, or one quick
run. Ask only what survives the test in step 3.

## Permissions granted

"Completion" authorizes edits, branches, commits, pushes, rebasing with
`--force-with-lease` on this task's branch, opening PRs ready for review,
merging once the merge gate passes, installing dev dependencies in the
project, running any test, browser, app, or dev-server check, and starting
subagents. None of these need a question.

It also authorizes deleting data, once the data is backed up and the backup
is proven. Copy it somewhere outside the thing you're deleting, then check
the copy three ways before you delete anything. The count of files, rows, or
keys matches. The checksums or a full diff match. A real restore or read-back
of a sample works. If you can't make a backup you can prove, the delete waits
for the user. Name the backup's path in the report.

Always pause before deploying, force-pushing a shared branch, sending
messages, publishing, or spending money. These reach people or cost
something a revert can't give back.

## 1. Define done

Before the first change, write the goal in one sentence and done as a
predicate you can check yourself (tests green, the repro no longer fails, the
page renders the new state, the PR merged, zero old callers left). A duration
or a feeling is not a predicate.

If the request can be read more than one way, pick the reading that best
serves the user's goal, state it on the first line, and go. Ask only if the
readings lead to large, different work that would be costly to throw away.
Even then, see whether the cheaper reading can be built first and shown.

## 2. Drive to it

Work in small units that each end in a check. For each unit, make the
smallest change the evidence supports, verify it against the real thing (not
"it compiles"), keep it if it moved the predicate, and revert it if it
didn't. Changes that "might help" get reverted, not left in.

- **Plateau means pivot, not stop.** When an approach stalls, change it. When
  two fixes built on the same assumption both fail, write that assumption
  down and test it before trying a third.
- **Side problems that block the goal are yours.** A broken test, a flaky
  check, a missing script, stale docs, a bad config. Fix them, in their own
  commit or PR if they're out of scope, then go back to the predicate.
- **Waiting is not idling.** For CI or review, watch the PR
  (`watch_pull_request` in T3 Code) and keep going on anything independent.
  Never end a turn while a check you need is still running unless you've set
  up something to wake you.
- **Never relax the predicate.** Finishing a smaller task and calling it the
  real one is the worst outcome. If done can't be reached, say so.

## 3. The ask test

Before you put a question to the user, run it through these in order. The
first one that answers it wins, and you don't ask.

1. **Is it already answered?** Look in the user's messages, the repo's
   instructions (AGENTS.md, CLAUDE.md, README), memory, git history, and
   earlier threads. A rule the user already set is an answer.
2. **Can I find out?** Read the code, the docs, the logs, the issue. Search
   the web for library behavior.
3. **Can I settle it by running something?** Prototype both options, measure,
   or try it in a scratch branch. Evidence beats a guess and beats a question.
4. **Can it be undone cheaply?** Then it's yours. Pick what the user would
   most likely pick, based on their past choices and the repo's patterns, do
   it, and note it under "Calls I made" with how to reverse it.
5. **Is it a check?** "Can you test this?" is never a question for the user.
   Run it yourself in the browser, the app, a hidden display, or a script.

What survives all five is a real question. There are only three kinds:

- **One-way doors.** The actions in "Always pause" above, and a delete you
  can't back up.
- **Taste or product calls** that no experiment settles and that would be
  expensive to redo, such as naming a public API or choosing what users see.
- **Access only the user has.** A password, a token, a sign-in, a physical
  device. Ask for it with the harness's secret tool (`request_secret` in T3
  Code), never in chat.

When you do ask, first do all the work up to the gate, so their answer is the
last step and not the first. Batch the questions, lead each with your
recommendation and the evidence for it, and keep working on everything that
doesn't depend on the answer.

## 4. Keep a trail

For any run longer than a few steps, keep a short list of each decision, why,
and its evidence (a commit, a `file:line`, a check result). It feeds the
report and lets a fresh agent pick up the work if the context fills or the
session dies. For long or unattended runs, write it to `decisions.md` in the
scratch area, not the repo.

## 5. Finish

Check the whole result against the step 1 predicate on the real product, not
just the unit checks. Then reread the diff and cut anything that didn't earn
its place, such as debug code, temporary tests, and guards for states that
can't happen.

A verdict is verified, not verified, or inconclusive. Inconclusive is not a
pass. Don't hide a negative.

## Merge gate

All true on the latest commit before you merge:

- Proof covers every change in the diff.
- Required checks are green and review bots finished, with each finding fixed
  or dismissed with a reason.
- No human review still requests changes.
- The branch is up to date with the default branch and mergeable. `BEHIND` or
  `DIRTY` means rebase and verify again.

Merge with the repo's normal method, never `--admin`. Name the merge commit in
the report so the user can revert it in one command.

## Report

Lead with whether it's done. Back each claim with what you ran, or label it
inferred or a guess. Link files and PRs instead of pasting output.

```
**Done:** <yes / no / blocked>. <the predicate and its final state>

**What changed:** <1 to 3 lines, with links>

**Proof:** <what you ran and what it showed>

**Calls I made:** <each decision you took instead of asking, and how to undo it>

**Undo:** <merge commit to revert, backup paths for anything deleted>

**Needs you:** <each one-way door or real question, recommendation first>, or "Nothing."
```

Skip empty sections. "Needs you" should usually say "Nothing". Anything else
in it must have failed every step of the ask test.
