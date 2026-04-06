# codex-rollout-export

Small CLI helpers for exporting local Codex rollout logs into readable Markdown.

Codex already stores session logs locally in `~/.codex/sessions/.../rollout-*.jsonl`, but the raw files are event logs, not end-user transcripts. This repository turns those logs into:

- a full export with developer prompts, tool calls, and tool outputs
- a compact chat export with only `USER` / `ASSISTANT`

This is a proof-of-concept around the gap discussed in:

- `openai/codex#2880` `Copy/Export Message as Markdown`
- `openai/codex#5781` `Add chat export support using existing Codex logs` (closed as duplicate of `#2880`)

## Requirements

- `jq` 1.6+
- `sqlite3` only for the optional thread listing helper

## Install

Clone the repository and run the scripts directly:

```bash
git clone git@github.com:savinmikhail/codex-rollout-export.git
cd codex-rollout-export
```

Or add `bin/` to your `PATH`.

## Usage

### 1. List recent Codex threads

```bash
bin/codex-rollout-list
bin/codex-rollout-list 50
CODEX_STATE_DB=~/.codex/state_5.sqlite bin/codex-rollout-list
```

Example output:

```text
019d5e38-7af7-7f43-9c98-a2956cf97584 | 2026-04-06 14:09:52 | Нужно внести hotfix в инфраструктурную конфигурацию проекта. | /home/user/.codex/sessions/2026/04/05/rollout-....jsonl
```

### 2. Export one rollout

```bash
bin/codex-rollout-export ~/.codex/sessions/2026/04/05/rollout-....jsonl
```

This writes two files in the current directory:

- `rollout-....-full.md`
- `rollout-....-chat.md`

### 3. Export to a custom prefix

```bash
bin/codex-rollout-export ~/.codex/sessions/2026/04/05/rollout-....jsonl ./exports/incident
```

This writes:

- `./exports/incident-full.md`
- `./exports/incident-chat.md`

## Output modes

### Full export

Includes:

- session metadata
- developer/system messages present in the rollout
- user messages
- assistant messages
- tool calls
- tool outputs
- web search calls

Useful for:

- postmortems
- debugging agent behavior
- incident writeups
- reproducibility notes

### Chat export

Includes:

- session metadata
- user messages
- assistant messages

Excludes:

- tool calls
- tool outputs
- developer prompts
- encrypted reasoning records

By default it also skips the initial Codex bootstrap block that often starts with:

```text
# AGENTS.md instructions for ...
```

This keeps the transcript closer to the human conversation.

## Security note

Rollout logs can contain:

- secrets typed by the user
- API keys pasted into prompts
- tool outputs with environment details
- local filesystem paths
- internal instructions

Treat exported Markdown files as sensitive by default.

## How it works

Codex rollout files are JSONL event logs. The exporter reads `response_item` events and normalizes only the human-meaningful parts:

- `message`
- `function_call`
- `function_call_output`
- `custom_tool_call`
- `custom_tool_call_output`
- `web_search_call`

The compact export ignores the rest.

## Limitations

- This relies on Codex local file formats that are not an official stable export API.
- Future Codex versions may change the event schema.
- Some sessions may still contain duplicates or noisy tool output.
- Encrypted/internal reasoning is intentionally not decoded.

## License

MIT
