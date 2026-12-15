---
name: pickup
description: Pick up the user's last T3 Code thread. Use when the user says "pickup", "pick up the last thread", "take over where we left off", or "settle the last thread".
---

# Pickup

Take over the user's last T3 Code thread, settle it and finish what it left open. Treat
its transcript as a record of what was attempted, not as proof that any of it
works.

A "pickup" request authorizes committing and pushing to the old thread's
branch and PRs, rebasing that branch and pushing with `--force-with-lease`
against the head you started from, watching its PRs from this thread, and
settling the old thread. Never merge or close a PR unless the user approved it
in the old thread.

## 1. Find the thread

Use the thread the user names or links. Otherwise call `t3_thread_list` with
`settled: false`, skip `currentThreadId`, and take the one with the newest
`updatedAt`. If it's still `running`, `waiting`, or `starting`, ask before
taking it over. Name it by its `link` in your first update.

## 2. List what the user asked for

Read the whole thread with `t3_thread_read` (start at `afterPosition: -1`, then
follow `nextPosition`). If it runs past about 150 items, hand the reading to
one subagent and keep only what it sends back: the concern list, the branch,
the PRs, and where things stood.

A concern is anything the user asked for in their own messages, including
corrections and conditions like "don't touch Y". When a later message corrects
an earlier one, the later one wins. Mark each concern:

- **Done:** you can see it in the code, a commit, a PR, or an answer. The old
  agent saying so doesn't count.
- **Partly:** started, or missing part of what was asked.
- **Open:** never addressed, or the code contradicts what the agent claimed.
- **Dropped:** the user withdrew it. Leave it out of the count.

## 3. Take over the branch

Get the checkout and branch from `t3_worktree_list` and the PRs from
`list_thread_pull_requests`, and work there using absolute paths. Fetch, then
check `git status` and `git log` before touching anything. Leave uncommitted
changes as they are (never reset, stash, or clean them). If the PR already
merged or the problem is fixed on the default branch, skip to step 5.

## 4. Fix what's open

Work through the open and partly done concerns, most important first,
following the repo's rules and any conditions the user set in the old thread.
Don't redo work you already verified, and only mark a fix done after running
the narrowest check that proves it.

Leave product choices, merges, irreversible steps, and anything that needs
access you don't have for the user. If a concern is bigger than this pickup,
don't start it; say what it would take instead. Call `watch_pull_request` on
any PR still waiting on CI or review.

## 5. Settle the old thread

Once this thread owns the PRs and nothing is still running in the old one,
call `t3_thread_organize` with `action: "settle"` and the old `threadId`.
Leave this thread unsettled.

## Report

Write it so the user can scan it in 15 seconds. Name the old thread by its
`link` and each PR by number and link. Always include the progress bar: 10
cells, `▓` for the share of concerns done and `░` for the rest. If you couldn't
verify something, say so on that concern's line.

```
**Picked up:** <thread link>, settled (or why not)

**What it is:** <the goal in one sentence>

▓▓▓▓▓▓▓░░░ 7/10 concerns addressed (70%)

- ✅ <concern>. <what was done> (fixed now / already done)
- 🟡 <concern>. <what's left>
- ⬜ <concern>. <why it's still open>

**Where it's at:** <PR link, CI and review state>

**What's left:** <1 to 3 steps>

**Needs you:** <each decision, your recommendation first>, or "Nothing."
```
