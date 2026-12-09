# GOTCHAS

Trap → symptom → fix. Add a line whenever someone hits one.

| Trap | Symptom | Fix |
| --- | --- | --- |
| Camera and mic need HTTPS or localhost | `navigator.mediaDevices` is undefined on the phone at http://192.168… | Phone scans from a photo (`<input type=file accept="image/*" capture>`); voice runs on the PC at localhost |
| `go:embed` can't reach parent folders | `pattern ../ui/dist: invalid pattern syntax` | Build script copies `ui/dist` to `app/web/dist`; embed `all:dist` with a committed `.gitkeep` |
| Windows Firewall | Phone can't connect | Installer adds an inbound rule for private networks only |
| Router blocks devices from seeing each other | Phone can't connect even with the firewall rule | Fallback: PC and phone on the owner's phone hotspot |
| PC IP changes after restart | Old QR stops working | Regenerate the QR on every start |
| Port 8765 in use | Server fails to start | Try 8766–8775; put the chosen port in the QR and health check |
| Excel has `stock.xlsx` open | Write fails (file locked) | Write `stock-copy.xlsx`, show a notice, retry later |
| Legacy `.xls` files | Import fails | Parse in the browser with SheetJS, send rows as JSON |
| SQLite busy errors under load | `database is locked` | `SetMaxOpenConns(1)`, `busy_timeout(5000)`, WAL mode |
| Wrong PC clock | Bills dated in the past | Warn when PC time is earlier than the latest bill |
| Unsigned .exe | "Windows protected your PC" | Trials: install in person (More info → Run anyway); buy a code-signing certificate before wide release |
| Floats in money | Totals off by a paisa | Integers only (ADR-003) |
