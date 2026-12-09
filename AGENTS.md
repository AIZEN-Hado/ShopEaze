# AGENTS.md — Shop App

Shared instructions for every coding agent on this repo (Claude Code, Codex, and any tool that reads AGENTS.md).
Keep this file short: it loads into every session and every subagent. Detail lives in `.agents/`.

## What we are building

An offline-first billing, stock and purchase-order app for small Indian shops (grocery, medical, and others).
A single Go program runs on the shop PC with a SQLite database and serves a React UI. It opens in an Edge app
window, and phones on the same Wi-Fi join by scanning a QR code. AI voice features are a paid add-on that
goes through our own relay server. Full design: `.agents/memory/ARCHITECTURE.md`.

## Two roles, one workflow

| Role | Job | Claude Code | Codex |
| --- | --- | --- | --- |
| **Planner** (architect) | System design, API flows, data model, task breakdown, review, owns memory | `.claude/agents/planner.md` · `opus` · effort `high` | `.codex/agents/planner.toml` · `gpt-6.2-astra` · effort `high` |
| **Implementer** | Executes exactly one task brief, writes code and tests, reports back | `.claude/agents/implementer.md` · `sonnet` · effort `high` | `.codex/agents/implementer.toml` · `gpt-6.2-sol` · effort `high` |

- **The main session is the Planner** unless you were started as the implementer or given a task brief to execute.
- Full role instructions: `.agents/roles/PLANNER.md` and `.agents/roles/IMPLEMENTER.md`. Read yours before working.

```
Human ask → Planner reads memory → designs → writes brief(s) in .agents/tasks/
         → spawns Implementer per brief → Implementer codes + tests + appends report
         → Planner reviews diff → updates memory → moves brief to tasks/done/
```

## Persistent memory (read this instead of re-reading the codebase)

`.agents/memory/` is the project's shared, committed memory. It exists so no agent has to scan the repo to
understand it.

| File | Holds | Who reads it |
| --- | --- | --- |
| `STATUS.md` | What's done, in progress, next; who is on what | Planner, every session, first |
| `PROJECT_MAP.md` | Every folder and key file with a one-line purpose | Planner |
| `ARCHITECTURE.md` | Components, data flows, API flows | Planner |
| `API.md` | Every endpoint: method, path, request, response, errors | Planner (pastes the parts a brief needs) |
| `DATA_MODEL.md` | Tables, columns, invariants | Planner (pastes the parts a brief needs) |
| `CONVENTIONS.md` | Code style, commands, naming, error format | Everyone, including implementers |
| `DECISIONS.md` | Numbered decision records, append-only | Planner |
| `GOTCHAS.md` | Traps already hit and how we avoid them | Planner |

Rules:

1. Only the Planner edits `.agents/memory/`. Implementers put new facts under "Notes for memory" in their report.
2. Memory must match the code. When you change code, update the matching memory file in the same session.
3. Facts, not stories. Replace stale lines; don't append history (except `DECISIONS.md`).
4. If memory and code disagree, the code is right: fix memory, then continue.

## Task briefs

- Live in `.agents/tasks/`, one file per task, from `.agents/tasks/TEMPLATE.md`.
- ID format: `T-<initials>-<NNN>` (e.g. `T-AB-014`), so two people can plan at once without clashing. The starter task is `T-001`.
- A brief must be complete: an implementer reads the brief, `CONVENTIONS.md` and the files the brief lists, and nothing else.
- Finished briefs (with the implementer's report) move to `.agents/tasks/done/`.

## Hard rules for every agent

- Money is integer paise (`int64`). Never floats for money.
- Every stock change writes a `stock_moves` row in the same transaction. `stock_moves` is append-only.
- No new dependency without a decision record in `DECISIONS.md`.
- No API keys or secrets in the repo or in the desktop app. AI keys live only on the relay server.
- Don't push to a remote unless a human asks. Don't rewrite git history.
- Run the checks in `CONVENTIONS.md` before saying something works.
- UI text goes in `ui/src/i18n/*.json`, never hard-coded.

## Commands (details in CONVENTIONS.md)

```bash
cd app && go vet ./... && go test ./...        # Go checks
cd ui && npx tsc --noEmit && npm run build     # UI checks
./scripts/build.sh                             # full build → dist/
```
