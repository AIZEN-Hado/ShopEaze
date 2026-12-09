# DATA_MODEL

SQLite through `modernc.org/sqlite`. This file mirrors the migrations in `app/internal/db/migrations/` exactly.
State: **planned** — becomes `built` when T-001 lands `001_init.sql`.

## Invariants

1. Money: integer paise (`*_paise`). GST rate: integer basis points (`gst_rate_bp`, 1800 = 18%).
2. Quantity: integer in the product's base unit — `pc` pieces, `g` grams, `ml` millilitres.
3. `stock_moves` is append-only (triggers block UPDATE and DELETE). Stock = `SUM(qty_delta)`.
4. `products.stock_cache` and `batches.qty_cache` change only in the same transaction as the `stock_moves` insert.
5. Times are TEXT in RFC 3339 UTC.
6. Template-specific fields (size, colour, IMEI, warranty…) go in `products.extra_json` until they earn a column.

## Schema (001_init.sql)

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

`schema_migrations (version INTEGER PRIMARY KEY, applied_at TEXT NOT NULL)` is created by `db.Migrate()` itself, not by a migration file.
