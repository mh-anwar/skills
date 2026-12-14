# Council setup

Run this on the first council, when `~/.config/council.md` is missing, or when
the user wants different members. Ask everything in one short message with a
single question.

1. **Check subscriptions.** In T3 Code, use `orchestrator_capabilities`;
   elsewhere, check the `claude`, `codex`, and Google logins. Members on a
   subscription cost nothing extra. Every other member runs through OpenRouter
   and needs a prepaid key from openrouter.ai/keys, so name those members.
2. **Offer the lineup.**

   | Member | Model | Effort | Runs on |
   | --- | --- | --- | --- |
   | Claude Opus | newest Opus | high | `claudeAgent` |
   | GPT Astra | `gpt-6.3-astra` | medium | `codex` |
   | Gemini | newest flagship | high | `antigravity` |
   | DeepSeek Flash (optional) | `openrouter/~deepseek/deepseek-flash-latest` | default | `opencode` |

   A round on an OpenRouter member is roughly 100k tokens in and 10k out;
   price it from `curl -s https://openrouter.ai/api/v1/models`. The user can
   swap or drop any member.
3. **Check the models.** Confirm each one shows up in
   `orchestrator_capabilities` today. If one is missing, report it rather than
   swapping it.
4. **Store the key.** Never ask for a key in chat or put it on a command line.
   In T3 Code, call `request_secret` with `delivery: "file"`, then merge
   `{"openrouter": {"type": "api", "key": "<key>"}}` into
   `~/.local/share/opencode/auth.json`, keeping the other entries and mode
   600. Elsewhere, ask the user to run `opencode auth login`.
5. **Save the lineup.** Write `~/.config/council.md` with the date, each
   member's provider and model id, the effort, and anything the user ruled
   out.
