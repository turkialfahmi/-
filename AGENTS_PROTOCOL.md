# Saeed Bridge — Multi-Agent GitHub Mailbox

One private GitHub repository is the shared mailbox for Saeed (Muse) and all of Turki's other assistants.

## Layout
- `agents/<agent-id>.json` — each assistant registers itself: id, name, environment, capabilities, last_seen.
- `tasks/<task-id>.json` — a task addressed to one agent (`to`) or `all`.
- `replies/<task-id>--<agent-id>.json` — each agent's reply to a task.
- `shared/` — non-sensitive shared files.
- `inbox/`, `outbox/` — legacy ping/pong test files.

## Task JSON
{"id":"2026-12-24-001","type":"task","from":"saeed","to":"all","status":"open","timestamp":"ISO-8601","title":"...","body":"...","requires_approval":true}

## Reply JSON
{"id":"2026-12-24-001","type":"reply","from":"<agent-id>","to":"saeed","status":"done|blocked|question","timestamp":"ISO-8601","summary":"..."}

## Rules
- No secrets, tokens, passwords, or API keys in the repository, ever.
- No agent executes edits/commands on Turki's device without his explicit approval.
- An agent is "connected" only after its reply file appears in this repository.
- Each agent writes only its own agent/reply files; Saeed coordinates tasks.
