# API

Base: `http://<host>:<port>/api/v1` · JSON in and out · field names `snake_case` · money in paise (integers)
· quantities in the product's base unit (pieces, grams or millilitres) · times RFC 3339 UTC.

Error body (every non-2xx response):

```json
{ "error": { "code": "product_not_found", "message_key": "errors.product_not_found" } }
```

`message_key` is an i18n key the UI translates. Status codes: 400 bad input, 401 not paired, 404 not found,
409 conflict (e.g. duplicate barcode, not enough stock), 500 unexpected.

## Endpoints

| Method | Path | Purpose | Task | State |
| --- | --- | --- | --- | --- |
| GET | `/health` | Liveness + app id for single-instance check | T-001 | planned |
| GET | `/settings` | Shop settings (name, GSTIN, template, language, printer) | Day 1 | planned |
| PUT | `/settings` | Update settings (needs owner PIN header) | Day 1 | planned |
| GET | `/products?query=&low=&limit=&offset=` | List/search products | Day 1 | planned |
| POST | `/products` | Create product (+ barcodes, batches) | Day 1 | planned |
| PATCH | `/products/{id}` | Update product fields | Day 1 | planned |
| GET | `/products/by-barcode/{code}` | Lookup for scanning | Day 2 | planned |
| POST | `/import/preview` | Guess column mapping for uploaded rows | Day 1 | planned |
| POST | `/import/commit` | Upsert products + opening stock | Day 1 | planned |
| POST | `/bills` | Create bill, deduct stock in one transaction | Day 2 | planned |
| GET | `/bills?date=YYYY-MM-DD` | Bills for a day | Day 2 | planned |
| POST | `/bills/{id}/cancel` | Cancel bill, reverse stock | Day 2 | planned |
| POST | `/purchases` | Record stock in | Day 2 | planned |
| GET | `/stock/low` | Products at or below min_stock | Day 3 | planned |
| GET | `/stock/expiring?days=30` | Batches expiring within N days | Day 3 | planned |
| GET | `/reorder` | Reorder suggestions grouped by supplier | Day 3 | planned |
| GET | `/events` | Server-Sent Events stream (`stock.changed`, `bill.created`, `settings.changed`) | Day 3 | planned |
| POST | `/pair/start` | Start phone pairing (PC only, localhost) | Day 3 | planned |
| POST | `/pair/confirm` | Phone confirms code + PIN, gets device cookie | Day 3 | planned |
| POST | `/voice/ask` | Forward audio to relay, answer intent locally | Day 4 | planned |

Relay (separate service, `relay/`): `POST /relay/v1/ask` with header `Authorization: Bearer <shop token>`.

## Contracts

### GET /health → 200

```json
{ "ok": true, "app": "shopapp", "version": "0.1.0", "db": "ok" }
```

(Planner: add a contract block here for each endpoint when its brief is written; mark the row `built` when done.)
