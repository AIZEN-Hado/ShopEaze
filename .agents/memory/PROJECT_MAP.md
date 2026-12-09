# PROJECT_MAP

Every folder and key file with a one-line purpose. `(planned)` = not created yet.
Planner: update this when a task adds, moves or deletes files. Implementers: never search the repo; ask for paths in the brief.

```
/
├── AGENTS.md                      Shared agent instructions (all tools)
├── CLAUDE.md                      Imports AGENTS.md + Claude Code notes
├── .claude/
│   ├── settings.json              Makes "planner" the default Claude Code session agent
│   └── agents/
│       ├── planner.md             Claude planner: opus, effort high
│       └── implementer.md         Claude implementer: sonnet, effort high
├── .codex/
│   ├── config.toml                Codex main session = planner on gpt-6.2-astra high; max 4 threads
│   └── agents/
│       ├── planner.toml           Codex planner: gpt-6.2-astra, high
│       └── implementer.toml       Codex implementer: gpt-6.2-sol, high
├── .agents/
│   ├── README.md                  How the agent system works (for humans)
│   ├── roles/                     Full role instructions (single source for both tools)
│   ├── memory/                    Shared project memory (this folder)
│   └── tasks/                     Task briefs; TEMPLATE.md; done/ for finished briefs
├── app/                           (planned) Go program that runs on the shop PC
│   ├── go.mod                     (planned) module "shopapp"
│   ├── main.go                    (planned) startup: data dir, DB, server, single instance, open browser
│   ├── internal/
│   │   ├── db/                    (planned) Open(), Migrate(), embedded SQL migrations
│   │   ├── server/                (planned) HTTP routes, JSON helpers, SPA file serving
│   │   ├── browser/               (planned) open Edge/Chrome in --app mode per OS
│   │   ├── products/              (planned) product + barcode + batch logic
│   │   ├── billing/               (planned) bills, GST, stock deduction transaction
│   │   ├── stock/                 (planned) stock_moves, low stock, expiry, reorder
│   │   ├── importer/              (planned) Excel/CSV import commit
│   │   ├── excelsync/             (planned) stock.xlsx mirror (excelize)
│   │   ├── backup/                (planned) daily VACUUM INTO backups
│   │   ├── pairing/               (planned) QR pairing, device tokens, LAN binding
│   │   └── events/                (planned) Server-Sent Events hub
│   └── web/
│       ├── embed.go               (planned) //go:embed all:dist
│       └── dist/                  (planned) copy of ui/dist made by the build script
├── ui/                            (planned) React + TypeScript + Vite screens for PC and phone
│   └── src/
│       ├── screens/               (planned) one file per screen
│       ├── components/            (planned) shared UI pieces
│       ├── i18n/                  (planned) en.json, hi.json
│       └── api.ts                 (planned) typed fetch helpers for /api/v1
├── relay/                         (planned) Go service on the Oracle VM: holds AI keys, enforces caps
├── installer/                     (planned) Inno Setup script
├── site/                          (planned) static download page
├── scripts/                       (planned) build.sh, build.ps1
└── dist/                          (planned, git-ignored) build output
```
