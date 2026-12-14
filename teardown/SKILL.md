---
name: teardown
description: First-principles attack on code, a design, a plan, a PR, or an idea. Use when the user says "teardown", "tear this down", "attack this", "first principles this", or "challenge every assumption".
---

# Teardown

Attack the target from first principles. Assume it's wrong until evidence says
otherwise, and only count an assumption as holding once it has survived a test
that could have failed.

This is read-only: don't change code, post anything, or open PRs. Report what
you find and let the user decide what to act on.

## 1. Pin the target

Use whatever the user names; otherwise use the current branch's diff against
its base. Write its goal in one sentence, and only ask if you really can't
tell. Read the actual code, doc, or plan, not a summary of it.

## 2. Rebuild it from zero

Before judging the target, design your own version from the bare goal and the
hard constraints (user needs, physics, law, money, deadlines), and question
whether the goal itself is right. Write your design down before reading
further so the target doesn't anchor you.

## 3. List the assumptions

Write down every belief the target rests on, each as one sentence that could
be false. Look in particular at:

- whether the problem is real, matters, and is actually this problem
- who the users are and what they notice
- which constraints are real and which are just habit
- why each big design choice beat its alternatives
- numbers, library behavior, "this never happens", and "this is already
  handled"
- what the tests and checks actually prove

## 4. Attack each one

Steelman the assumption first. Then find an observation that would come out
differently if it were false, and go make it: run the code, write a repro, read
the source and its history, check docs or data, or search the web. Spend most
of your effort on the assumptions everything else depends on. Give each one a
verdict:

- **Broken:** evidence shows it's false.
- **Shaky:** true today by luck, coincidence, or something that will change.
- **Unproven:** nothing checks it. Name the check that would.
- **Holds:** you tried to break it and couldn't.

## 5. Compare

Put your from-zero design next to the real one. Each difference is either a
lesson for the target or something you missed; say which.

## With council

If the user says "with council", also give each member in
`~/.config/council.md` the same read-only brief in parallel with
`delegate_task`: the target, its goal, and steps 2 to 5, without your own
conclusions. Verify every finding yourself, keep only what the evidence backs,
and note which models found it.

## Report

```
**Target:** <what, and its goal>

**Verdict:** <does it stand, and what's most wrong>

**Broken**
- <assumption>. <evidence>. <what it changes>

**Shaky**
- <assumption>. <why it's fragile>

**Unproven**
- <assumption>. <the check that would settle it>

**From zero:** <the simplest design and how it differs>

**Recommendation:** <keep, change, or rethink, and the first move>
```

Skip empty sections, and leave out assumptions that held unless the user
expected them to fall. Back each claim with what you ran or read, or label it
inferred. Finding nothing broken is a valid result.
