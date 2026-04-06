# OpenAI Codex Issue Comment Draft

Primary issue:

- https://github.com/openai/codex/issues/2880

Related duplicate:

- https://github.com/openai/codex/issues/5781

Suggested comment:

```md
I built a small proof-of-concept exporter around the local Codex rollout logs:

https://github.com/savinmikhail/codex-rollout-export

What it does:

- reads local `~/.codex/sessions/.../rollout-*.jsonl`
- exports a full Markdown transcript with:
  - user / assistant messages
  - developer prompts present in the rollout
  - tool calls
  - tool outputs
- also exports a compact `USER / ASSISTANT` chat-only transcript
- includes a small helper for listing recent threads from `~/.codex/state_5.sqlite`

Why I’m linking it here:

- it confirms the data needed for export is already available locally
- users clearly want to turn Codex sessions into readable artifacts for:
  - documentation
  - postmortems
  - GitHub issues
  - reproducibility
- the current workaround is possible, but rough, because `rollout-*.jsonl` is an event log rather than a first-class transcript export

This repo is not meant as “the final solution”, just as a concrete PoC that shows the feature is useful and feasible.

The ideal built-in version would still be something like:

- `codex export <session>`
- transcript export from the TUI transcript viewer
- maybe both `chat` and `full` modes

Related duplicate for context:
- #5781
```
