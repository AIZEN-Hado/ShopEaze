# CONVENTIONS

Everyone reads this, including implementers. Rules and commands only.

## Stack and versions

- Go 1.26 in `app/` and `relay/`, module `shopapp`. SQLite driver `modernc.org/sqlite` (pure Go, `CGO_ENABLED=0`).
- React + TypeScript + Vite in `ui/`. Tailwind CSS v4. Node LTS.
- Targets: Windows 10/11 (amd64 first, also 386 and arm64), Linux amd64/arm64, macOS amd64/arm64. No Windows 7.

## Commands (run before reporting DONE)

```bash
# Go
cd app && gofmt -l . && go vet ./... && go test ./...      # gofmt -l must print nothing
# UI
cd ui && npx tsc --noEmit && npm run build
# Full build (UI → app/web/dist → binaries in dist/)
./scripts/build.sh            # Linux/macOS/Git Bash
./scripts/build.ps1           # Windows PowerShell
```

## Go

- One package per domain under `app/internal/<domain>`. `main.go` only wires things together.
- Exported functions take `context.Context` first when they touch the DB or network.
- Wrap errors: `fmt.Errorf("create bill: %w", err)`. Never `panic` outside `main`.
- DB: `*sql.DB` passed in, never global. Every stock change: one `tx`, insert `stock_moves`, update caches, commit.
- Money `int64` paise; GST `int64` basis points; quantities `int64` base units. No `float64` in money paths.
- Rounding: compute tax per line in paise with integer maths, round half up: `(amount*rate_bp + 5000) / 10000`.
- Time: `time.Now().UTC().Format(time.RFC3339)` for storage.
- Handlers: decode → validate → call domain function → encode. JSON helpers live in `internal/server`.
- Tests: table-driven, next to the code (`*_test.go`), temp DB via `t.TempDir()`. Every stock-changing function
  has a test that checks `SUM(qty_delta)` equals the cached stock afterwards.

## TypeScript / React

- Strict mode on. No `any` without a comment saying why.
- One screen per file in `ui/src/screens/`, shared pieces in `ui/src/components/`.
- All API calls through typed helpers in `ui/src/api.ts`. Money arrives as paise; format with `formatRupees(paise)`.
- All text through i18n keys in `ui/src/i18n/en.json` and `hi.json`. No hard-coded UI strings.
- Low-literacy UI rules: big icon + 1–2 words per button, colour has meaning (red = low/expiring, green = ok),
  no confirm pop-ups (use Undo), help button in the same corner on every screen.

## API

- Prefix `/api/v1`, JSON, `snake_case` fields, error body as in `API.md`.

## Dependencies

- Adding any Go module or npm package needs an ADR in `DECISIONS.md` first (planner).
- Approved so far: `modernc.org/sqlite`, `github.com/xuri/excelize/v2`, `react`, `react-dom`, `vite`, `typescript`,
  `tailwindcss`, `xlsx` (SheetJS), `zxing-wasm`.

## Git

- Commit message: `<task ID>: <title>`. Planner commits after review. Nobody pushes without a human asking.
- Never commit `dist/`, `ui/node_modules/`, `app/web/dist/` contents (except `.gitkeep`), `.env`, or any key.
