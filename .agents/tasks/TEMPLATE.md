# <ID> — <title>

Status: READY | IN PROGRESS | DONE | BLOCKED
Owner: implementer · Planner: <initials> · Depends on: <IDs or none> · Exploration budget: 0 extra files

## Goal

One sentence describing the outcome a command can check.

## Context

Up to 10 lines: why this task exists and which decisions apply (cite ADR numbers). Paste facts here;
don't tell the implementer to go and read memory files.

## Files to read

- `path/to/file.go` lines 10–60 — why
- (or "none")

## Files to create / modify

| Path | Action | What |
| --- | --- | --- |
| `app/internal/x/x.go` | create | … |

## Interfaces and contracts

Exact signatures, types, SQL, JSON bodies, error codes and i18n keys. The implementer copies these as written.

```go
// signatures here
```

## Steps

1. …
2. …

## Tests to write

- `TestName` — what it checks

## Acceptance checks

```bash
command
# expected: …
```

## Do not touch

- `.agents/memory/*`, other briefs, and any file not listed above.

<!-- The implementer appends "## Implementer report" below this line. -->
