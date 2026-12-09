# ARCHITECTURE

## Shape

- **Shop PC:** one Go binary (`app/`). It owns the SQLite file, serves the React UI and the JSON API on port 8765
  (falls back to 8766–8775), keeps `stock.xlsx` and daily backups, and opens Edge with `--app=http://127.0.0.1:<port>/`.
  Until the pairing task, the server binds 127.0.0.1 only.
- **Phone:** a browser on the same Wi-Fi. Joins by scanning a QR code shown on the PC, then confirms a 4-digit PIN.
  Uses the same UI with phone layouts. Scans barcodes from a photo (`<input type=file capture>`), because live camera
  and mic need HTTPS or localhost.
- **Counter devices:** USB barcode scanner (types digits + Enter), receipt printer through the browser's print dialog.
- **Online, optional:** static download site + GitHub Releases; `relay/` on an Oracle Cloud VM for the paid AI add-on.

Nothing in billing, stock, Excel or printing needs the internet.

## Data directory

- Windows: `%LOCALAPPDATA%\ShopApp\` · other OS: `os.UserConfigDir()/ShopApp/`
- Contains: `shop.db` (+ `-wal`, `-shm`), `backups/`, `photos/`, `exports/stock.xlsx`, `logs/`

## Flows

### Sale (billing with automatic stock deduction)

1. Cashier scans or taps items; UI builds the cart locally.
2. UI → `POST /api/v1/bills` with items, payment mode, client request id (idempotency).
3. Server, in ONE transaction: insert `bills`, insert `bill_items`, for each item pick batch (medical: earliest
   expiry with stock), insert `stock_moves` (reason `sale`, negative qty), update `products.stock_cache` and
   `batches.qty_cache`, commit.
4. Server publishes SSE event `stock.changed` with product ids; all open screens refresh those rows.
5. Excel mirror schedules a `stock.xlsx` rewrite 5 s later (debounced).
6. UI shows the bill with a 10 s Undo; Undo = `POST /api/v1/bills/{id}/cancel` → reversing `stock_moves` (reason `cancel`).

### Purchase (stock in)

Same as a sale but reason `purchase`, positive qty, creates batches when batch/expiry are given.

### Excel import

1. UI reads the file with SheetJS (.xls, .xlsx, .csv) → rows as JSON.
2. UI → `POST /api/v1/import/preview` → server guesses column mapping by fuzzy header match, returns mapping + 20 sample rows + problems.
3. Owner ticks or fixes columns → `POST /api/v1/import/commit` → products upserted, opening stock written as `stock_moves` (reason `opening`).

### Phone pairing

1. PC → `POST /api/v1/pair/start` → server returns a one-time code and the LAN URL; PC shows the QR.
2. Phone opens the URL → `POST /api/v1/pair/confirm` with code + PIN → server stores a device row with a hashed token, sets a cookie.
3. Requests from non-private IP ranges are always refused.

### Voice question (paid add-on, demo runs on the PC)

1. PC UI records audio (mic allowed on localhost) → `POST /api/v1/voice/ask` on the local server.
2. Local server → relay `POST /relay/v1/ask` with the shop token and audio.
3. Relay checks caps (25 questions/shop/day, ₹1,500/month total) → Sarvam speech-to-text → small model maps the text to one of ~30 fixed intents → returns `{intent, params}`.
4. Local server answers the intent from SQLite (numbers never come from the AI) → text → relay TTS or recorded clips → UI plays it.

### Reorder list

`reorder_qty = ceil(avg_daily_sales_28d × (supplier.lead_days + safety_days)) − stock`, only when > 0, grouped by supplier.
Printed through the browser (Save as PDF); WhatsApp text summary via a `wa.me` link.
