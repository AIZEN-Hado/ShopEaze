# T-001 — App skeleton: Go server + embedded UI + SQLite + app window

Status: READY
Owner: implementer · Planner: shared starter task · Depends on: none · Exploration budget: 0 extra files

## Goal

Running the built binary creates the SQLite database with all tables, serves the React page and `GET /api/v1/health`
from inside the binary on 127.0.0.1:8765, opens an app-style browser window, and a second launch just reopens the window.

## Context

- Day 0 of the build plan. The repo has no app code yet; this task creates the skeleton every later task builds on.
- Decisions: Go 1.26 + `modernc.org/sqlite`, no CGO (ADR-001, ADR-002); integers for money (ADR-003);
  `stock_moves` append-only via triggers (ADR-004).
- Data folder: `%LOCALAPPDATA%\ShopApp\` on Windows, `os.UserConfigDir()/ShopApp/` elsewhere.
- `go:embed` can't reach `../ui/dist`, so the build script copies `ui/dist` into `app/web/dist`. A committed
  `app/web/dist/.gitkeep` keeps `go build` working before the UI is built.
- Server binds 127.0.0.1 only in this task. LAN access for phones comes with the pairing task.
- The UI text in `App.tsx` is temporary and hard-coded; i18n arrives in the Day 1 setup task. This is the one allowed exception.

## Files to read

- none (new code). `CONVENTIONS.md` as always.

## Files to create / modify

| Path | Action | What |
| --- | --- | --- |
| `.gitignore` | create | Ignore build output, node_modules, local DBs |
| `app/go.mod`, `app/go.sum` | create | Module `shopapp`, Go 1.26, requires `modernc.org/sqlite` |
| `app/main.go` | create | Startup: data dir, log file, single instance, DB, server, window |
| `app/internal/db/db.go` | create | `Open`, `Migrate` |
| `app/internal/db/migrations/001_init.sql` | create | Full schema (below) |
| `app/internal/db/db_test.go` | create | Migration + append-only test |
| `app/internal/server/server.go` | create | Routes, `WriteJSON`, `WriteError`, SPA file server |
| `app/internal/browser/open.go` | create | `OpenApp(url)` per OS |
| `app/web/embed.go` | create | `//go:embed all:dist` |
| `app/web/dist/.gitkeep` | create | Empty file |
| `ui/` | create | Vite React + TypeScript app (template), then edit 2 files below |
| `ui/vite.config.ts` | modify | Add dev proxy for `/api` |
| `ui/src/App.tsx` | replace | Status page that calls `/api/v1/health` |
| `scripts/build.sh` | create | Build UI, copy, build binaries (Linux/macOS/Git Bash) |
| `scripts/build.ps1` | create | Same for Windows PowerShell |

## Interfaces and contracts

```go
// package db
func Open(path string) (*sql.DB, error)
func Migrate(ctx context.Context, d *sql.DB) error

// package server
func New(d *sql.DB, ui fs.FS, version string) http.Handler
func WriteJSON(w http.ResponseWriter, status int, v any)
func WriteError(w http.ResponseWriter, status int, code string)

// package browser
func OpenApp(url string) error
```

`GET /api/v1/health` → 200 `{"app":"shopapp","db":"ok","ok":true,"version":"0.1.0"}`
Any other `/api/...` path → 404 `{"error":{"code":"not_found","message_key":"errors.not_found"}}`

## Steps

1. From the repo root create the UI: `npm create vite@latest ui -- --template react-ts`, then `cd ui && npm install`.
2. In `ui/vite.config.ts` keep the plugin import the template generated and add only the `server.proxy` block shown below.
3. Replace `ui/src/App.tsx` with the listing below. Leave the other template files as they are.
4. `mkdir -p app && cd app && go mod init shopapp`, set the `go` line in `go.mod` to `go 1.26`, then `go get modernc.org/sqlite@latest`.
5. Create every Go file and the SQL file exactly as listed below.
6. `cd app && go mod tidy`.
7. Create `scripts/build.sh` (make it executable: `chmod +x scripts/build.sh`) and `scripts/build.ps1` as listed.
8. Create `.gitignore` as listed and the empty `app/web/dist/.gitkeep`.
9. Run the acceptance checks.

## Listings

### `.gitignore`

```gitignore
dist/
ui/node_modules/
ui/dist/
app/web/dist/*
!app/web/dist/.gitkeep
.env
*.db
*.db-wal
*.db-shm
```

### `ui/vite.config.ts` (add the `server` block)

```ts
export default defineConfig({
  plugins: [react()],
  server: {
    proxy: { '/api': 'http://127.0.0.1:8765' },
  },
})
```

### `ui/src/App.tsx`

```tsx
import { useEffect, useState } from 'react'

type Health = { ok: boolean; app: string; version: string; db: string }

export default function App() {
  const [health, setHealth] = useState<Health | null>(null)
  const [failed, setFailed] = useState(false)

  useEffect(() => {
    fetch('/api/v1/health')
      .then((r) => r.json() as Promise<Health>)
      .then(setHealth)
      .catch(() => setFailed(true))
  }, [])

  const line = failed
    ? 'Server not reachable'
    : health
      ? `Running · v${health.version} · database ${health.db}`
      : 'Starting…'

  return (
    <main style={{ fontFamily: 'system-ui, sans-serif', fontSize: 32, padding: 48 }}>
      <h1>Shop App</h1>
      <p>{line}</p>
    </main>
  )
}
```

### `app/web/embed.go`

```go
// Package web holds the built UI, copied here from ui/dist by the build script.
package web

import "embed"

// Dist contains dist/ (index.html and assets). "all:" includes dot files, so the
// committed .gitkeep keeps the build working before the UI has been built.
//
//go:embed all:dist
var Dist embed.FS
```

### `app/internal/db/db.go`

```go
// Package db opens the SQLite database and applies embedded migrations.
package db

import (
	"context"
	"database/sql"
	"embed"
	"fmt"
	"io/fs"
	"sort"
	"strconv"
	"strings"
	"time"

	_ "modernc.org/sqlite" // registers the "sqlite" driver (pure Go, no CGO)
)

//go:embed migrations/*.sql
var migrationsFS embed.FS

// Open opens or creates the database at path with WAL journaling, full sync,
// foreign keys on and a 5 s busy timeout. One connection avoids "database is locked".
func Open(path string) (*sql.DB, error) {
	dsn := path + "?_pragma=journal_mode(WAL)&_pragma=synchronous(FULL)&_pragma=foreign_keys(1)&_pragma=busy_timeout(5000)"
	d, err := sql.Open("sqlite", dsn)
	if err != nil {
		return nil, fmt.Errorf("open db: %w", err)
	}
	d.SetMaxOpenConns(1)
	if err := d.Ping(); err != nil {
		d.Close()
		return nil, fmt.Errorf("ping db: %w", err)
	}
	return d, nil
}

// Migrate applies every embedded migration not yet recorded in schema_migrations,
// in filename order (001_, 002_, ...). Safe to call on every start.
func Migrate(ctx context.Context, d *sql.DB) error {
	if _, err := d.ExecContext(ctx, `CREATE TABLE IF NOT EXISTS schema_migrations (version INTEGER PRIMARY KEY, applied_at TEXT NOT NULL)`); err != nil {
		return fmt.Errorf("create schema_migrations: %w", err)
	}
	names, err := fs.Glob(migrationsFS, "migrations/*.sql")
	if err != nil {
		return fmt.Errorf("list migrations: %w", err)
	}
	sort.Strings(names)
	for _, name := range names {
		base := strings.TrimPrefix(name, "migrations/")
		version, err := strconv.Atoi(strings.SplitN(base, "_", 2)[0])
		if err != nil {
			return fmt.Errorf("migration %s: bad version prefix: %w", base, err)
		}
		var n int
		if err := d.QueryRowContext(ctx, `SELECT COUNT(*) FROM schema_migrations WHERE version = ?`, version).Scan(&n); err != nil {
			return fmt.Errorf("check migration %d: %w", version, err)
		}
		if n > 0 {
			continue
		}
		body, err := migrationsFS.ReadFile(name)
		if err != nil {
			return fmt.Errorf("read %s: %w", base, err)
		}
		tx, err := d.BeginTx(ctx, nil)
		if err != nil {
			return fmt.Errorf("begin %s: %w", base, err)
		}
		if _, err := tx.ExecContext(ctx, string(body)); err != nil {
			tx.Rollback()
			return fmt.Errorf("apply %s: %w", base, err)
		}
		if _, err := tx.ExecContext(ctx, `INSERT INTO schema_migrations (version, applied_at) VALUES (?, ?)`, version, time.Now().UTC().Format(time.RFC3339)); err != nil {
			tx.Rollback()
			return fmt.Errorf("record %s: %w", base, err)
		}
		if err := tx.Commit(); err != nil {
			return fmt.Errorf("commit %s: %w", base, err)
		}
	}
	return nil
}
```

### `app/internal/db/migrations/001_init.sql`

```sql
CREATE TABLE settings (
  key   TEXT PRIMARY KEY,
  value TEXT NOT NULL
);

CREATE TABLE suppliers (
  id         INTEGER PRIMARY KEY,
  name       TEXT NOT NULL,
  phone      TEXT,
  gstin      TEXT,
  lead_days  INTEGER NOT NULL DEFAULT 2,
  created_at TEXT NOT NULL
);

CREATE TABLE products (
  id               INTEGER PRIMARY KEY,
  name             TEXT NOT NULL,
  name_local       TEXT,
  unit             TEXT NOT NULL DEFAULT 'pc' CHECK (unit IN ('pc','g','ml')),
  category         TEXT,
  sale_price_paise INTEGER NOT NULL DEFAULT 0,
  mrp_paise        INTEGER,
  gst_rate_bp      INTEGER NOT NULL DEFAULT 0,
  hsn              TEXT,
  min_stock        INTEGER NOT NULL DEFAULT 0,
  supplier_id      INTEGER REFERENCES suppliers(id),
  photo_path       TEXT,
  stock_cache      INTEGER NOT NULL DEFAULT 0,
  extra_json       TEXT NOT NULL DEFAULT '{}',
  active           INTEGER NOT NULL DEFAULT 1,
  created_at       TEXT NOT NULL,
  updated_at       TEXT NOT NULL
);
CREATE INDEX idx_products_name ON products(name);

CREATE TABLE product_barcodes (
  barcode    TEXT PRIMARY KEY,
  product_id INTEGER NOT NULL REFERENCES products(id)
);

CREATE TABLE batches (
  id         INTEGER PRIMARY KEY,
  product_id INTEGER NOT NULL REFERENCES products(id),
  batch_no   TEXT NOT NULL,
  expiry     TEXT,
  mrp_paise  INTEGER,
  qty_cache  INTEGER NOT NULL DEFAULT 0,
  UNIQUE (product_id, batch_no)
);
CREATE INDEX idx_batches_expiry ON batches(expiry);

CREATE TABLE devices (
  id         INTEGER PRIMARY KEY,
  name       TEXT NOT NULL,
  token_hash TEXT NOT NULL UNIQUE,
  paired_at  TEXT NOT NULL,
  last_seen  TEXT
);

CREATE TABLE bills (
  id                INTEGER PRIMARY KEY,
  bill_no           TEXT NOT NULL UNIQUE,
  fy                TEXT NOT NULL,
  request_id        TEXT UNIQUE,
  created_at        TEXT NOT NULL,
  subtotal_paise    INTEGER NOT NULL,
  tax_paise         INTEGER NOT NULL,
  total_paise       INTEGER NOT NULL,
  payment_mode      TEXT NOT NULL CHECK (payment_mode IN ('cash','upi','card','credit')),
  status            TEXT NOT NULL DEFAULT 'final' CHECK (status IN ('final','cancelled')),
  device_id         INTEGER REFERENCES devices(id)
);

CREATE TABLE bill_items (
  id               INTEGER PRIMARY KEY,
  bill_id          INTEGER NOT NULL REFERENCES bills(id),
  product_id       INTEGER NOT NULL REFERENCES products(id),
  batch_id         INTEGER REFERENCES batches(id),
  qty              INTEGER NOT NULL CHECK (qty > 0),
  unit_price_paise INTEGER NOT NULL,
  gst_rate_bp      INTEGER NOT NULL,
  line_total_paise INTEGER NOT NULL
);

CREATE TABLE purchases (
  id          INTEGER PRIMARY KEY,
  supplier_id INTEGER REFERENCES suppliers(id),
  invoice_no  TEXT,
  created_at  TEXT NOT NULL,
  total_paise INTEGER NOT NULL DEFAULT 0
);

CREATE TABLE purchase_items (
  id          INTEGER PRIMARY KEY,
  purchase_id INTEGER NOT NULL REFERENCES purchases(id),
  product_id  INTEGER NOT NULL REFERENCES products(id),
  batch_id    INTEGER REFERENCES batches(id),
  qty         INTEGER NOT NULL CHECK (qty > 0),
  cost_paise  INTEGER NOT NULL
);

CREATE TABLE stock_moves (
  id         INTEGER PRIMARY KEY,
  product_id INTEGER NOT NULL REFERENCES products(id),
  batch_id   INTEGER REFERENCES batches(id),
  qty_delta  INTEGER NOT NULL CHECK (qty_delta <> 0),
  reason     TEXT NOT NULL CHECK (reason IN ('opening','sale','purchase','return','cancel','adjust')),
  ref_type   TEXT,
  ref_id     INTEGER,
  created_at TEXT NOT NULL
);
CREATE INDEX idx_stock_moves_product ON stock_moves(product_id, created_at);

CREATE TRIGGER stock_moves_no_update BEFORE UPDATE ON stock_moves
BEGIN SELECT RAISE(ABORT, 'stock_moves is append-only'); END;

CREATE TRIGGER stock_moves_no_delete BEFORE DELETE ON stock_moves
BEGIN SELECT RAISE(ABORT, 'stock_moves is append-only'); END;
```

### `app/internal/db/db_test.go`

```go
package db

import (
	"context"
	"path/filepath"
	"strings"
	"testing"
	"time"
)

func TestMigrateIsIdempotentAndStockMovesAreAppendOnly(t *testing.T) {
	ctx := context.Background()
	d, err := Open(filepath.Join(t.TempDir(), "test.db"))
	if err != nil {
		t.Fatalf("open: %v", err)
	}
	defer d.Close()

	for i := 1; i <= 2; i++ {
		if err := Migrate(ctx, d); err != nil {
			t.Fatalf("migrate run %d: %v", i, err)
		}
	}

	var applied int
	if err := d.QueryRowContext(ctx, `SELECT COUNT(*) FROM schema_migrations`).Scan(&applied); err != nil {
		t.Fatalf("count migrations: %v", err)
	}
	if applied != 1 {
		t.Fatalf("schema_migrations rows = %d, want 1", applied)
	}

	var mode string
	if err := d.QueryRowContext(ctx, `PRAGMA journal_mode`).Scan(&mode); err != nil {
		t.Fatalf("journal_mode: %v", err)
	}
	if mode != "wal" {
		t.Fatalf("journal_mode = %q, want wal", mode)
	}

	now := time.Now().UTC().Format(time.RFC3339)
	res, err := d.ExecContext(ctx, `INSERT INTO products (name, created_at, updated_at) VALUES ('Test soap', ?, ?)`, now, now)
	if err != nil {
		t.Fatalf("insert product: %v", err)
	}
	pid, _ := res.LastInsertId()
	if _, err := d.ExecContext(ctx, `INSERT INTO stock_moves (product_id, qty_delta, reason, created_at) VALUES (?, 10, 'opening', ?)`, pid, now); err != nil {
		t.Fatalf("insert stock move: %v", err)
	}

	for _, stmt := range []string{
		`UPDATE stock_moves SET qty_delta = 5`,
		`DELETE FROM stock_moves`,
	} {
		_, err := d.ExecContext(ctx, stmt)
		if err == nil || !strings.Contains(err.Error(), "append-only") {
			t.Fatalf("%s: err = %v, want an append-only error", stmt, err)
		}
	}
}
```

### `app/internal/server/server.go`

```go
// Package server holds the HTTP routes, JSON helpers and the UI file server.
package server

import (
	"database/sql"
	"encoding/json"
	"io/fs"
	"net/http"
	"path"
	"strings"
)

type Server struct {
	db      *sql.DB
	ui      fs.FS
	version string
}

// New returns the app's HTTP handler: JSON API under /api/v1, the UI everywhere else.
func New(d *sql.DB, ui fs.FS, version string) http.Handler {
	s := &Server{db: d, ui: ui, version: version}
	mux := http.NewServeMux()
	mux.HandleFunc("GET /api/v1/health", s.health)
	mux.HandleFunc("/api/", func(w http.ResponseWriter, r *http.Request) {
		WriteError(w, http.StatusNotFound, "not_found")
	})
	mux.Handle("/", spa(ui))
	return mux
}

func (s *Server) health(w http.ResponseWriter, r *http.Request) {
	dbState := "ok"
	if err := s.db.PingContext(r.Context()); err != nil {
		dbState = "error"
	}
	WriteJSON(w, http.StatusOK, map[string]any{
		"ok":      dbState == "ok",
		"app":     "shopapp",
		"version": s.version,
		"db":      dbState,
	})
}

// WriteJSON writes v as JSON with the given status code.
func WriteJSON(w http.ResponseWriter, status int, v any) {
	w.Header().Set("Content-Type", "application/json; charset=utf-8")
	w.WriteHeader(status)
	_ = json.NewEncoder(w).Encode(v)
}

// WriteError writes the standard error body: {"error":{"code":..., "message_key":"errors.<code>"}}.
func WriteError(w http.ResponseWriter, status int, code string) {
	WriteJSON(w, status, map[string]any{
		"error": map[string]string{"code": code, "message_key": "errors." + code},
	})
}

// spa serves files from ui and falls back to index.html for unknown paths,
// so client-side routes like /billing work on reload.
func spa(ui fs.FS) http.Handler {
	files := http.FileServer(http.FS(ui))
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		p := strings.TrimPrefix(path.Clean(r.URL.Path), "/")
		if p == "" {
			p = "index.html"
		}
		if _, err := fs.Stat(ui, p); err != nil {
			r = r.Clone(r.Context())
			r.URL.Path = "/"
		}
		files.ServeHTTP(w, r)
	})
}
```

### `app/internal/browser/open.go`

```go
// Package browser opens the app in an app-style window (no address bar) when a
// Chromium browser is installed, otherwise in the default browser.
package browser

import (
	"os"
	"os/exec"
	"path/filepath"
	"runtime"
)

// OpenApp starts a browser window for url and returns without waiting for it.
func OpenApp(url string) error {
	switch runtime.GOOS {
	case "windows":
		candidates := []struct{ env, rel string }{
			{"ProgramFiles(x86)", `Microsoft\Edge\Application\msedge.exe`},
			{"ProgramFiles", `Microsoft\Edge\Application\msedge.exe`},
			{"LOCALAPPDATA", `Google\Chrome\Application\chrome.exe`},
			{"ProgramFiles", `Google\Chrome\Application\chrome.exe`},
		}
		for _, c := range candidates {
			base := os.Getenv(c.env)
			if base == "" {
				continue
			}
			p := filepath.Join(base, c.rel)
			if fileExists(p) {
				return exec.Command(p, "--app="+url).Start()
			}
		}
		return exec.Command("rundll32", "url.dll,FileProtocolHandler", url).Start()
	case "darwin":
		if err := exec.Command("open", "-na", "Google Chrome", "--args", "--app="+url).Run(); err == nil {
			return nil
		}
		return exec.Command("open", url).Start()
	default:
		for _, name := range []string{"google-chrome", "chromium", "chromium-browser", "microsoft-edge"} {
			if p, err := exec.LookPath(name); err == nil {
				return exec.Command(p, "--app="+url).Start()
			}
		}
		return exec.Command("xdg-open", url).Start()
	}
}

func fileExists(p string) bool {
	info, err := os.Stat(p)
	return err == nil && !info.IsDir()
}
```

### `app/main.go`

```go
// Command shopapp runs the Shop App on the shop PC: database, local server and app window.
package main

import (
	"context"
	"encoding/json"
	"errors"
	"flag"
	"fmt"
	"io"
	"io/fs"
	"log"
	"net"
	"net/http"
	"os"
	"path/filepath"
	"runtime"
	"time"

	"shopapp/internal/browser"
	"shopapp/internal/db"
	"shopapp/internal/server"
	"shopapp/web"
)

const (
	version   = "0.1.0"
	firstPort = 8765
	lastPort  = 8775
)

func main() {
	noBrowser := flag.Bool("no-browser", false, "start the server without opening a window")
	flag.Parse()

	dir, err := dataDir()
	if err != nil {
		log.Fatalf("data dir: %v", err)
	}
	if err := os.MkdirAll(filepath.Join(dir, "logs"), 0o755); err != nil {
		log.Fatalf("create data dir: %v", err)
	}
	logFile, err := os.OpenFile(filepath.Join(dir, "logs", "app.log"), os.O_CREATE|os.O_APPEND|os.O_WRONLY, 0o644)
	if err == nil {
		defer logFile.Close()
		log.SetOutput(io.MultiWriter(os.Stderr, logFile))
	}

	// Single instance: if the app already answers, open its window and exit.
	if url, ok := findRunning(); ok {
		fmt.Printf("already running at %s\n", url)
		if !*noBrowser {
			if err := browser.OpenApp(url); err != nil {
				log.Printf("open browser: %v", err)
			}
		}
		return
	}

	d, err := db.Open(filepath.Join(dir, "shop.db"))
	if err != nil {
		log.Fatalf("%v", err)
	}
	defer d.Close()
	if err := db.Migrate(context.Background(), d); err != nil {
		log.Fatalf("%v", err)
	}

	ui, err := fs.Sub(web.Dist, "dist")
	if err != nil {
		log.Fatalf("ui files: %v", err)
	}

	ln, port, err := listen()
	if err != nil {
		log.Fatalf("%v", err)
	}
	url := fmt.Sprintf("http://127.0.0.1:%d/", port)
	log.Printf("Shop App %s listening on %s (data: %s)", version, url, dir)

	if !*noBrowser {
		go func() {
			if err := browser.OpenApp(url); err != nil {
				log.Printf("open browser: %v", err)
			}
		}()
	}

	srv := &http.Server{Handler: server.New(d, ui, version), ReadHeaderTimeout: 10 * time.Second}
	if err := srv.Serve(ln); err != nil && !errors.Is(err, http.ErrServerClosed) {
		log.Fatalf("serve: %v", err)
	}
}

// dataDir is %LOCALAPPDATA%\ShopApp on Windows and <user config dir>/ShopApp elsewhere.
func dataDir() (string, error) {
	if runtime.GOOS == "windows" {
		if base := os.Getenv("LOCALAPPDATA"); base != "" {
			return filepath.Join(base, "ShopApp"), nil
		}
	}
	base, err := os.UserConfigDir()
	if err != nil {
		return "", err
	}
	return filepath.Join(base, "ShopApp"), nil
}

// listen binds 127.0.0.1 on the first free port from firstPort to lastPort.
// LAN binding for phones is added later by the pairing task.
func listen() (net.Listener, int, error) {
	for p := firstPort; p <= lastPort; p++ {
		ln, err := net.Listen("tcp", fmt.Sprintf("127.0.0.1:%d", p))
		if err == nil {
			return ln, p, nil
		}
	}
	return nil, 0, fmt.Errorf("no free port between %d and %d", firstPort, lastPort)
}

// findRunning reports the URL of an already running Shop App, if any.
func findRunning() (string, bool) {
	client := &http.Client{Timeout: 300 * time.Millisecond}
	for p := firstPort; p <= lastPort; p++ {
		url := fmt.Sprintf("http://127.0.0.1:%d/", p)
		resp, err := client.Get(url + "api/v1/health")
		if err != nil {
			continue
		}
		var body struct {
			App string `json:"app"`
		}
		_ = json.NewDecoder(resp.Body).Decode(&body)
		resp.Body.Close()
		if body.App == "shopapp" {
			return url, true
		}
	}
	return "", false
}
```

### `scripts/build.sh`

```bash
#!/usr/bin/env bash
# Builds the UI, copies it into the Go app and builds binaries into dist/.
set -euo pipefail
ROOT="$(cd "$(dirname "$0")/.." && pwd)"

echo "==> UI"
cd "$ROOT/ui"
npm ci
npm run build

echo "==> Copy ui/dist -> app/web/dist"
rm -rf "$ROOT/app/web/dist"
mkdir -p "$ROOT/app/web/dist"
cp -R "$ROOT/ui/dist/." "$ROOT/app/web/dist/"
touch "$ROOT/app/web/dist/.gitkeep"

echo "==> Go binaries"
mkdir -p "$ROOT/dist"
cd "$ROOT/app"
export CGO_ENABLED=0
EXE="$(go env GOEXE)"
go build -ldflags "-s -w" -o "$ROOT/dist/shopapp$EXE" .
GOOS=windows GOARCH=amd64 go build -ldflags "-s -w -H=windowsgui" -o "$ROOT/dist/ShopApp-windows-amd64.exe" .
GOOS=windows GOARCH=386   go build -ldflags "-s -w -H=windowsgui" -o "$ROOT/dist/ShopApp-windows-386.exe" .
GOOS=linux   GOARCH=amd64 go build -ldflags "-s -w" -o "$ROOT/dist/shopapp-linux-amd64" .

echo "Built into $ROOT/dist"
```

### `scripts/build.ps1`

```powershell
# Builds the UI, copies it into the Go app and builds Windows binaries into dist\.
$ErrorActionPreference = 'Stop'
$Root = Split-Path -Parent $PSScriptRoot

function Check($what) { if ($LASTEXITCODE -ne 0) { throw "$what failed (exit $LASTEXITCODE)" } }

Write-Host '==> UI'
Push-Location (Join-Path $Root 'ui')
npm ci; Check 'npm ci'
npm run build; Check 'npm run build'
Pop-Location

Write-Host '==> Copy ui\dist -> app\web\dist'
$webDist = Join-Path $Root 'app\web\dist'
if (Test-Path $webDist) { Remove-Item -Recurse -Force $webDist }
New-Item -ItemType Directory -Force $webDist | Out-Null
Copy-Item -Recurse -Force (Join-Path $Root 'ui\dist\*') $webDist
New-Item -ItemType File -Force (Join-Path $webDist '.gitkeep') | Out-Null

Write-Host '==> Go binaries'
$out = Join-Path $Root 'dist'
New-Item -ItemType Directory -Force $out | Out-Null
Push-Location (Join-Path $Root 'app')
$env:CGO_ENABLED = '0'
$env:GOOS = 'windows'
$env:GOARCH = 'amd64'
go build -ldflags '-s -w -H=windowsgui' -o (Join-Path $out 'ShopApp-windows-amd64.exe') .; Check 'go build amd64'
go build -ldflags '-s -w' -o (Join-Path $out 'shopapp-console.exe') .; Check 'go build console'
$env:GOARCH = '386'
go build -ldflags '-s -w -H=windowsgui' -o (Join-Path $out 'ShopApp-windows-386.exe') .; Check 'go build 386'
Remove-Item Env:GOOS, Env:GOARCH
Pop-Location

Write-Host "Built into $out"
```

## Tests to write

- `TestMigrateIsIdempotentAndStockMovesAreAppendOnly` (listed above, in `app/internal/db/db_test.go`) — migrations run twice
  without error and record one row, journal mode is WAL, and UPDATE/DELETE on `stock_moves` fail with "append-only".

## Acceptance checks

Run from the repo root on Linux, macOS or Git Bash:

```bash
cd app && gofmt -l . && go vet ./... && go test ./... && cd ..
# expected: gofmt prints nothing; "ok  shopapp/internal/db"

./scripts/build.sh
ls dist
# expected: ShopApp-windows-386.exe  ShopApp-windows-amd64.exe  shopapp  shopapp-linux-amd64

./dist/shopapp --no-browser &
sleep 2
curl -s http://127.0.0.1:8765/api/v1/health
# expected: {"app":"shopapp","db":"ok","ok":true,"version":"0.1.0"}
curl -s http://127.0.0.1:8765/ | grep -c 'id="root"'
# expected: 1
curl -s http://127.0.0.1:8765/api/v1/nope
# expected: {"error":{"code":"not_found","message_key":"errors.not_found"}}
./dist/shopapp --no-browser; echo "exit=$?"
# expected: "already running at http://127.0.0.1:8765/" then exit=0
kill %1
```

Manual check for the human (Windows 10/11): double-click `dist\ShopApp-windows-amd64.exe` → an Edge window with no
address bar opens within 3 seconds showing "Running · v0.1.0 · database ok", and `%LOCALAPPDATA%\ShopApp\shop.db` exists.
Double-click again → the window opens again and no second server starts.

## Do not touch

- `.agents/memory/*`, other briefs, `AGENTS.md`, `CLAUDE.md`, `.claude/`, `.codex/`.
- Don't add Tailwind, routing or i18n yet (Day 1 tasks).

<!-- The implementer appends "## Implementer report" below this line. -->
