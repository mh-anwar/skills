# skills

My agent skills for Claude Code and Codex.

| Skill | What it does |
|---|---|
| [pickup](pickup/SKILL.md) | Picks up the last T3 Code thread: takes over its branch and PRs, fixes the concerns left open, settles it and reports progress. |
| [bro](bro/SKILL.md) | Restates the last reply in plain, short words. Type `/bro`. From [pstack](https://github.com/backnotprop/pstack) (MIT). |
| [council](council/SKILL.md) | Reviews a change with Claude Opus, GPT Astra 6.3 and Gemini (DeepSeek on request), in rounds, until they all agree. Members come from `~/.config/council.md`. Adapted from [tstack](https://github.com/t3dotgg/tstack) (MIT). |
| [lock-in](lock-in/SKILL.md) | My working style, built on poteto-mode: smallest change, proven work, plain replies. Say "lock in". |
| [completion](completion/SKILL.md) | Takes a task to done without waiting on you: sets a checkable finish line, drives to it, and tests every urge to ask before asking. Say "completion". |
| [teardown](teardown/SKILL.md) | First-principles attack on anything: rebuilds it from zero and tries to break every assumption. Reports only. Add "with council" for more models. |
| [crash-review](crash-review/SKILL.md) | The one rulebook for crash watchers (laptop watchdog, treehouse fleet): incident format, shared dedupe key (`dedupe_key.py`), review/fix procedure, report format and rate limits. Watchers run `/crash-review <incident dir>`. |

## Install

Link a skill into your skills folder:

```bash
git clone git@github.com:mh-anwar/skills.git ~/skills
ln -s ~/skills/pickup ~/.claude/skills/pickup
```

`pickup` borrows ideas from [tstack](https://github.com/t3dotgg/tstack)'s takeover and catch-up and from [pstack](https://github.com/backnotprop/pstack)'s session-pickup and ketchup. `completion` borrows from [tstack](https://github.com/t3dotgg/tstack)'s full-send and full-stop and from [pstack](https://github.com/backnotprop/pstack)'s autonomous-run, never-block-on-the-human and figure-it-out. `lock-in` and `teardown` borrow from [pstack](https://github.com/backnotprop/pstack)'s poteto-mode, attack-the-premise and interrogate.
