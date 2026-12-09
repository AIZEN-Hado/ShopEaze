@AGENTS.md

## Claude Code specifics

- This repo sets the planner as the default session agent in `.claude/settings.json`.
  Start a plain session with `claude`, or force a role with `claude --agent planner` / `claude --agent implementer`.
- The planner delegates with the Agent tool to the `implementer` subagent. Prompt it with only:
  `Execute task brief .agents/tasks/<ID>.md. Follow .agents/roles/IMPLEMENTER.md.`
  Don't paste extra context into the prompt; everything it needs belongs in the brief.
- The implementer runs with `omitClaudeMd: true` to keep its context small, so its rules are in its own file
  and in `.agents/roles/IMPLEMENTER.md`. If you change a hard rule above, update those too.
- Don't use the built-in Explore agent to map the codebase. Read `.agents/memory/PROJECT_MAP.md` instead,
  then open only the files you need.
