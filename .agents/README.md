# Agent system — how to use it

Two roles work the same way in Claude Code and Codex:

| Role | Claude Code | Codex | Does |
| --- | --- | --- | --- |
| Planner | Opus, effort high | GPT-6.2 Astra, effort high | Designs the system, API flows and data model; writes task briefs; reviews; keeps memory |
| Implementer | Sonnet, effort high | GPT-6.2 Sol, effort high | Executes one brief; reads only what the brief lists |

## Why it saves tokens

- The planner keeps a map of the project in `.agents/memory/`, so nobody re-reads the codebase to understand it.
- Each brief carries every fact the implementer needs (paths, signatures, SQL, JSON, the bits of existing code to match),
  so the implementer reads 2–5 files instead of exploring.
- `AGENTS.md` stays short because it loads into every session and subagent. Detail lives in files that are read on demand.

## Setup (once)

1. Copy everything in this kit into the root of the repo, keeping the folder structure
   (`AGENTS.md`, `CLAUDE.md`, `.claude/`, `.codex/`, `.agents/`). Commit it so your teammate gets the same agents and memory.
2. Claude Code: nothing else. `.claude/settings.json` makes the planner the default session agent.
3. Codex: `.codex/config.toml` sets the main session to GPT-6.2 Astra at high effort. GPT-6.2 Astra and Sol need a
   Plus, Pro or Business plan (Enterprise/Edu admins must enable them; Free/Go don't have them).

## Daily use

**Claude Code**

```bash
claude                                   # starts as the planner
> Plan and build the Day 1 product list.  # planner writes briefs and runs implementers

claude --agent implementer "Execute task brief .agents/tasks/T-001-app-skeleton.md. Follow .agents/roles/IMPLEMENTER.md."
                                          # run one brief directly, without the planner
```

**Codex**

```bash
codex                                    # main session acts as planner (AGENTS.md + config.toml)
> Plan and build the Day 1 product list. Use the implementer agent for each brief.
> Have the implementer agent execute .agents/tasks/T-001-app-skeleton.md
```

## Working as a team

- Task IDs carry the planner's initials: `T-AB-014`, `T-CD-003`. No two people pick the same ID.
- `STATUS.md` has a line per person. Pull before planning; commit memory changes with the task.
- `DECISIONS.md` is append-only, so it rarely conflicts. If `STATUS.md` conflicts, keep both people's lines.
- Either tool can pick up a brief the other wrote: the brief format is the same.

## Folder guide

```
.agents/
├── README.md        this file
├── roles/           PLANNER.md, IMPLEMENTER.md — full instructions; both tools' agent files point here
├── memory/          STATUS, PROJECT_MAP, ARCHITECTURE, API, DATA_MODEL, CONVENTIONS, DECISIONS, GOTCHAS
└── tasks/           TEMPLATE.md, active briefs, done/ for finished ones
```

## Changing the models later

- Claude: edit `model:` / `effort:` in `.claude/agents/*.md` (`opus`, `sonnet`, `haiku`, `fable`, or a full model ID).
- Codex: edit `model` / `model_reasoning_effort` in `.codex/agents/*.toml` and `.codex/config.toml`.
- Update the table in `AGENTS.md` and in this file so they match.
