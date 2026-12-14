# 3W Stock

Stock and sales management system for 3W, an industrial refrigeration company. It replaced a Visual FoxPro desktop
program without moving the data into a database: the CSV export from FoxPro became the single source of truth, and
a multi-user application with live sync was built on top of it. FoxPro was retired.

> This repository is a showcase: it documents the project and doesn't contain its code. The code and the data
> belong to 3W.

![Spare parts](assets/repuestos.png)

## The problem

The spare-parts inventory, the customers, the orders and the quotes lived in an old Visual FoxPro program:

- Monolithic and tied to a single PC: two people in the office couldn't work at the same time.
- The data lived in files people also opened in Excel, and that habit wasn't going to change.
- Quotes and orders were put together by hand outside the system.

Moving everything into a new database meant stopping operations and losing Excel compatibility. The design
constraint was the opposite: **modernize without changing the data's format**.

## What was built

- **A Node.js server** that is the only process allowed to write the files. It loads every CSV into memory at
  startup and exposes a REST API per module.
- **An Electron + React desktop app** installed on every office PC. It never touches the data files: everything
  goes through the API.
- **Live sync over WebSocket**: when one PC saves, the others refresh the affected view without reloading.
- **Server-side export**: the stock list, and each order, quote, labor sheet and receipt as a document, in PDF and
  Word (and Excel for stock, orders and receipts).

Modules: spare parts (quick stock adjustment, below-minimum alert and filter), customers, orders, quotes, labor and
receipts. Spare parts and customers are in production; the other four are in validation and use.

## Architecture

```mermaid
flowchart LR
    subgraph PCS["Office PCs"]
        A["Electron + React app"]
        B["Electron + React app"]
        C["Electron + React app"]
    end

    subgraph SRV["Server (one instance on the local network)"]
        API["REST API<br/>Express"]
        STORE["CsvStore<br/>cache + per-file mutex<br/>+ atomic writes"]
        WS["WebSocket /ws"]
    end

    subgraph DISK["Server disk"]
        CSV["CSV files<br/>(original format, source of truth)"]
        BAK["Rotated backups<br/>before every write"]
    end

    A & B & C -- "HTTP" --> API
    API --> STORE
    STORE -- "backup → .tmp → rename" --> CSV
    STORE --> BAK
    STORE -- "csv-changed" --> WS
    WS -. "broadcast" .-> A & B & C
```

The core loop: a PC saves → the server takes the file's lock, saves a backup, writes to a temp file and renames it
(an atomic operation) → it announces over WebSocket which file changed → each PC requests only the affected section
again.

## Technical decisions

**CSV as the source of truth, with a byte-for-byte round trip.** The parser and serializer keep exactly the format
FoxPro produced: CRLF line endings, RFC 4180 quoting, padding and number formatting. A test reads every real file,
serializes it again and compares it with the original byte for byte, reporting the exact byte where a file first
differs; it has to match for every file before and after any parser change. That's why the files can still be
opened in Excel.

**Concurrency without a database.** A single process writes, with a mutex per file. Operations that touch several
files (an order's header and lines) take the locks in alphabetical order to avoid deadlocks. Writes go
`file.tmp` → `rename()`: if the process dies halfway, the original stays intact. The accepted trade-off is
*last-write-wins*, fine for a small office.

**Legacy IDs.** Customer, order, quote and labor IDs are reserved from a counters file and encoded in five-character
base 36, the same format the old system used, so new and old records live side by side. Receipts keep their legacy
numbering.

**Minimal sync payload.** The WebSocket only says which file changed, not the data. The client maps the file to its
section and requests it again. If the connection drops, it retries with exponential backoff and the UI shows the
connection state.

**Automatic backups.** Before every write a timestamped copy is saved, rotated per file.

## Stack

| Layer | Technology |
|---|---|
| Server | Node.js, Express, `ws` (JavaScript) |
| Storage | CSV files exported from the original system, no database |
| Export | `pdfkit`, `docx`, `exceljs` |
| Desktop | Electron 32, React 18, Vite |
| Distribution | NSIS installer for Windows with `electron-builder` |
| Office server | Raspberry Pi with PM2, or a PC on the local network |

## What changed for the business

- Several people work on the same stock at the same time, and each sees the others' changes right away.
- Spare parts below their minimum are flagged automatically and can be filtered.
- Quotes, orders and receipts come out of the system as documents instead of being put together by hand.
- The data stays in the same format as always: nothing got locked inside a new database, and the files can still be
  opened in Excel.
- Every write leaves a backup, so a data-entry mistake can be rolled back.

| Customers | Quotes |
|---|---|
| ![Customers](assets/clientes.png) | ![Quotes](assets/presupuestos.png) |

*Screenshots from a local run with fictional data.*

## Next steps

- Customer account balances and reports (stock valuation, sales by period).
- A one-way mirror to PostgreSQL, so stock data sits next to 3W's monitoring platform data and can be queried with
  AI, without touching the CSV as the source of truth.

## Role

Design, development and deployment end to end by Faustino Watschinger: survey of the old system, architecture,
server, desktop app, exporters, packaging and installation at the office.
