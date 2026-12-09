# DECISIONS

Append-only. To change a decision, add a new ADR that says `Supersedes ADR-00N`. Format: context → decision → consequences.

## ADR-001 · 2026-12-09 · Local Go program + SQLite + browser UI

- Context: shops have old PCs and unreliable internet; phones must join; Excel and printing must work offline.
- Decision: one Go binary serves a React UI and a JSON API from the shop PC, with SQLite (`modernc.org/sqlite`, no CGO).
  The PC shows the UI in Edge `--app` mode; phones use their browser over Wi-Fi.
- Consequences: one codebase for PC and phone; cross-compiles to every OS from one machine; no Electron/Tauri.

## ADR-002 · 2026-12-09 · Windows 10/11 and newer only

- Context: Windows 7 is about 0.66% of Windows PCs in India (Statcounter, June 2026); Go 1.21+ needs Windows 10;
  excelize 2.11.1 needs Go 1.26.
- Decision: target Windows 10/11 first, then Linux, then macOS. Build with Go 1.26.
- Consequences: current libraries and security fixes; Windows 7 shops are out of scope.

## ADR-003 · 2026-12-09 · Integers for money, tax and quantity

- Decision: money in paise (`int64`), GST in basis points, quantity in base units (pieces, grams, millilitres).
- Consequences: no float rounding errors; UI formats for display.

## ADR-004 · 2026-12-09 · Stock as an append-only ledger

- Decision: every change is a `stock_moves` row written in the same transaction as the bill/purchase;
  UPDATE/DELETE blocked by triggers; caches updated in the same transaction.
- Consequences: every unit is traceable; a power cut can't leave half a bill.

## ADR-005 · 2026-12-09 · AI only through our relay, keys never on shop PCs

- Decision: `relay/` on an Oracle Cloud free VM holds Sarvam keys, counts per-shop caps (25 voice questions/day,
  ₹1,500/month total during trials). The AI only maps speech to one of ~30 intents; numbers come from SQLite.
- Consequences: keys can't be pulled out of the .exe; costs stay capped; answers can't invent numbers.

## ADR-006 · 2026-12-09 · Shared agent memory in .agents/

- Decision: Planner (Opus high / GPT-6.2 Astra high) designs and writes complete briefs; Implementer
  (Sonnet high / GPT-6.2 Sol high) reads only the brief, CONVENTIONS.md and listed files. Memory in `.agents/memory/`,
  committed, edited only by the planner.
- Consequences: implementers start fast with small context; memory must be kept current or it misleads.
