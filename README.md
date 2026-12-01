# Invomanager

**A complete, offline-first point-of-sale system for shops in Algeria**

[![Release](https://img.shields.io/github/v/release/invomanager/invomanager?label=release&color=2EA043)](https://github.com/invomanager/invomanager/releases)
[![License](https://img.shields.io/badge/license-GPL--3.0--or--later-blue)](LICENSE)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6)
![Languages](https://img.shields.io/badge/languages-ar%20%C2%B7%20fr%20%C2%B7%20en-FFC300)

![Invomanager logo](assets/brand/invomanager-logo-horizontal.png)

Invomanager is a Windows desktop application that brings the till, stock, purchasing,
customers, credit, accounting exports and fiscal documents into one place. It is designed for
Algerian trade, including DZD money handling, Algerian VAT and stamp duty rules, trilingual
documents and hardware commonly found in local shops.

Everything needed for a normal sale, stock movement or Z close works without internet access.
The database stays on the shop's PC, and the software does not require an account or
subscription.

## What you can do

### Sell at the till

- Search products by name or scan a barcode.
- Build a cart with quantity, unit and product-variant support.
- Apply allowed discounts and promotions, with role-based approval for sensitive actions.
- Accept cash, CIB card, Edahabia, Baridimob/QR, cheque, bank or CCP transfer, customer credit,
  store credit and custom payment types.
- Split a payment across multiple methods and calculate change immediately.
- Apply stamp duty (droit de timbre), including the cash-based modes used by the application.
- Hold a ticket, recall it, continue it later and return or exchange sold items.
- Keep the sale flow fast with keyboard-friendly controls and product lookup.
- Use a serial scale or EAN-13 weight barcode and send totals to a VFD or second-monitor
  customer display.

### Manage stock

- Maintain products and variants, categories, units, selling prices and purchase costs.
- Track every stock change through an append-only movement ledger.
- Record sales, purchases, returns, adjustments, damage, loss, theft, expiry and transfers.
- Create stock counts in regular or blind mode, by location or category.
- Transfer stock between locations and review quantity differences.
- Use lots and expiry dates with FEFO-oriented workflows.
- Track serial numbers and IMEI values for electronics, phones and repair-oriented shops.
- Calculate weighted average cost (CMUP) and inspect the stock ledger.
- Configure whether the shop allows, warns about or blocks negative stock.
- Import product and stock data from XLSX, XLS, ODS or CSV files.

### Work with customers and credit

- Keep customer records and customer-specific document languages.
- Use customer credit (kridi) for approved accounts.
- Set credit limits and require manager approval when the limit is exceeded.
- Record payments on account and print numbered credit receipts.
- Review statements, ageing and customer balances.
- Track store credit and gift vouchers.
- Enrol customers in loyalty programs and earn or redeem points.
- Review the loyalty, voucher and customer-credit activity in reports.

### Buy from suppliers

- Create purchase orders and send or print them.
- Record partial or full goods receipts.
- Create supplier invoices and track supplier balances.
- Record supplier payments and reference numbers.
- Handle supplier returns and credit documents.
- Inspect purchase history and supplier statements.

### Create commercial documents

Invomanager supports drafts, validation and the final-document archive:

| Document | Purpose |
| --- | --- |
| Receipt / ticket | Proof of a counter sale |
| Invoice | Final customer invoice |
| Proforma | A pre-contract or pre-payment estimate |
| Quote | A formal commercial offer |
| Delivery note | Goods leaving the shop or being delivered |
| Credit note | A goods or financial correction linked to an earlier document |
| Return note | A record of goods returned |
| Customer order | A named order or reservation |
| Purchase order | An order sent to a supplier |
| Goods receipt | A quantity received from a supplier |
| Supplier invoice | An account payable to a supplier |
| Transfer | A stock movement between locations |

The same document may use Arabic, French or English wording. Each document type can have its own
layout and mandatory legal mentions, and validated documents cannot be silently edited or deleted.
Corrections are made through returns or credit notes. Document numbers are gap-free and continue
with per-type numbering and per-till series where needed.

### Print, scan and connect hardware

- Print thermal receipts on ESC/POS printers; Arabic text is rendered as a raster when needed.
- Print A4 or A5 documents and save them as PDF.
- Print product labels through TSPL or ZPL label printers.
- Configure Windows spooler, USB, network (TCP 9100) or COM printers.
- Connect barcode scanners and detect keyboard-wedge input.
- Use serial scales and weight barcodes.
- Open a cash drawer through supported printer or serial paths.
- Show totals on a serial VFD pole display.
- Run a branded customer display on a second monitor.
- Test devices from Settings and show printer or device status in the till.
- Print reprint queues and replacement labels from the document and label screens.

### Run one shop or several tills

Invomanager can operate as:

- **Standalone** — one PC, with no network or internet required.
- **Main PC / host** — shares the shop database and serves connected tills.
- **Client till** — a register on the shop network.

The LAN role supports local discovery, pairing, per-till document numbering and local offline
selling. If the host or network stops responding, the till keeps working locally and submits
transactions back when the connection returns. Master data is host-authorised and synchronized
with tills.

### Choose a trade template

The setup wizard and activity settings include 25 shop types: general grocery, butcher, bakery,
restaurant or café, pharmacy or parapharmacy, hardware shop, auto parts, clothing, phones,
cosmetics, stationery, wholesale, instalment sales, optics, pressing, salon, jewellery, gym,
kiosk, gas or crate return, importer, van sales, workshop and other. Applying a template can
turn on relevant modules and seed useful starting data.

Available vertical features include:

- Restaurants: dining modes, floor/table view, kitchen ticket workflow, split bills and bills by
  table or waiter.
- Repairs: service tickets, statuses, deposits, technicians and ready-for-collection reports.
- Instalment sales: contracts, customer guarantees and a view of overdue instalments.
- Wholesale: delivery rounds, stops and collections.
- Customer orders and appointments: order status, fulfilment and appointments.
- Loyalty and vouchers: points, exchange and gift vouchers.
- Jewellery: metal and fineness data, making charges and the special jeweller register.
- Pharmacy: controlled-medicine register support.
- Butcher and production: yield calculations and waste reporting.
- Pharmacy and flexy: activity-specific catalogue and sales support.
- Staff: employee files, shifts and advances.
- Zakat: a shop-entered nisab and retained calculation basis.

### Report and export

The report catalogue provides sales, purchase, stock, customer, credit, cash, profit and fiscal
views. Examples include:

- Sales summary, products, categories, customers, cashiers and payment methods.
- Period comparisons, top products, discounts, returns and detailed sales lines.
- Profit by period, product or category and profit and loss.
- Slow movers, loss prevention and stock levels or valuation.
- Low stock, expiry, stock movements and count variance.
- Supplier purchases and balances, customer balances and ageing.
- Credit activity and cash sessions or movements.
- Expenses and promotion declarations.
- VAT by rate, deductible VAT, stamp duty, G50, IFU turnover, supplier and customer registers,
  sales and purchase registers.
- Restaurant, pharmacy, butcher, flexy, repair, delivery, loyalty, jewellery and staff reports
  that appear when the relevant module is enabled.

Reports can be viewed in the app and printed or exported to PDF, XLSX or CSV. XLSX and CSV
exports use the selected interface language. A personal-data access report is available for
privacy administration.

### Import and move data

- Import products, customers, suppliers and stock.
- Preview CSV, XLS, XLSX or ODS data before import.
- Map columns to application fields and review validation errors.
- Accept Arabic and French CSV encodings as well as UTF-8.
- Export lists and reports to XLSX or CSV.
- Create a full shop backup and move the shop database to another PC.

### Protect and recover data

- SQLite database with WAL mode and crash-safe money transactions.
- Atomic sales so receipt, stock, audit and cash entries stay together.
- Integrity checks on startup and on a scheduled basis.
- Automatic backups at Z close, on a schedule and before updates or migrations.
- Hourly, daily and monthly rotating backups with configurable retention.
- Manual backups and copies to a second location, external drive or USB media.
- A guided restore that previews backups and checks them before use.
- Second-copy and optional encrypted backup support.
- Backup before database migration and recovery after a failed integrity check.
- Uninstall and reinstall keep the shop data outside the application folder.
- Deleting data requires an explicit, confirmed action.

### Manage users and permissions

- Create PIN-protected users and assign roles.
- Separate permissions for sales, discounts, voids, returns, reprints and price overrides.
- Protect cash opening and closing, paid-ins and paid-outs.
- Restrict product editing, purchasing, stock counts and transfers.
- Restrict customer credit, credit collection and credit-limit overrides.
- Give access to document types and fiscal reports by permission.
- Control company settings, users, hardware, backups and audit access.
- Lock the session after inactivity and end the current session securely.

### Configure and maintain the PC

The Settings area covers the shop identity, activity and modules, document layouts, sales rules,
payment types, keyboard shortcuts, expense categories, users, privacy, hardware, network, display,
backups, updates, diagnostics, data export and regulatory settings.

It also includes:

- RTL or LTR interface behavior, screen text size and on-screen keyboard options.
- Arabic, French and English UI languages, saved per user.
- Signed regulatory data packs for tax, stamp duty, wilayas and other fiscal references.
- Installer and application update controls.
- Release notes and device diagnostics.
- Audit-journal export and personal-data tools.
- A privacy and processing register for applicable Algerian data-protection duties.

### Fiscal controls and audit

- Integer-centime and integer-quantity money handling; no floating-point money totals.
- Tax and stamp-duty calculations live in the domain layer.
- Gap-free numbering for validated fiscal documents.
- Validated documents remain in the fiscal archive.
- Corrections are linked to their source document.
- The audit journal uses a hash chain so journal entries are tamper-evident.
- Fiscal archive export includes a SHA-256 manifest and a verifier.
- Sales and purchase registers, G50, VAT and stamp-duty statements are available.
- G9 supplier, annual customer and IFU views are included in the report catalogue.
- Fiscal and technical records are kept rather than silently deleted.

## Languages

Arabic (RTL), French and English are first-class languages throughout the interface and printed
documents. A user can choose one language, while a customer or document can use another print
language.

Document wording, amounts in letters, receipt messages and legal mentions can be rendered in the
three languages. Arabic and Latin product names are searchable together, and western or
Arabic-Indic digits can be configured where supported.

## What it does not do

Invomanager will not create fictive invoices, hide stock or sales, delete validated sales, or help
with tax evasion. Validated transactions are preserved. Use a return or credit note for a correction,
and keep the complete audit trail.

The source still contains a licence module in `crates/pos-license`. The free edition is controlled
by `free = true` in `src-tauri/license.toml`; it has no licence key, subscription or account gate.

## Requirements

| Requirement | Details |
| --- | --- |
| Operating system | Windows 10 version 1809 or later, or Windows 11 |
| Architecture | 64-bit; a 32-bit build is provided for older 32-bit Windows PCs |
| Runtime | Microsoft Edge WebView2 |
| Typical shop PC | 4 GB RAM or more, a Celeron-class processor and a local disk |
| Network | Not required for sales or local data; required only for connected tills |
| Internet | Used for setup downloads and signed updates, not for normal selling |

An online setup includes the WebView2 bootstrapper. An offline setup contains the runtime and can
be carried on USB. Some PCs may also need printer, scanner or scale drivers supplied by the
device manufacturer.

## Download

Use the setup distributed by the Invomanager project or download a tagged release from GitHub.
Every release should include `SHA256SUMS.txt`. Verify this file before installing a setup,
especially on a PC that will receive daily use.

> [!NOTE]
> Until the installers are code-signed for a verified publisher, Windows SmartScreen may show
> “Windows protected your PC.” Confirm that the downloaded file came from the project and matches
> `SHA256SUMS.txt` before choosing **More info** → **Run anyway**.

## Build from source

You need:

| Tool | Recommended version |
| --- | --- |
| Windows | 10 1809+ or 11 |
| Rust | Stable 1.95 or later, selected by [`rust-toolchain.toml`](rust-toolchain.toml) |
| Visual Studio Build Tools 2022 | “Desktop development with C++” workload |
| Node.js | 22.12 or later |
| pnpm | 10.32.1, the version declared in [`package.json`](package.json) |
| WebView2 | Evergreen runtime |

```powershell
corepack enable
pnpm install
pnpm tauri dev
```

Development data is stored in `%APPDATA%\dev.invomanager.pos\`. Remove or rename that folder to
start the setup wizard with fresh data.

Useful commands:

```powershell
pnpm build          # TypeScript check and production web build
pnpm test           # Vitest interface tests
pnpm test:rust      # Rust workspace tests
pnpm e2e            # Playwright end-to-end tests
pnpm i18n           # Check Arabic, French and English key parity
pnpm check          # Run the complete project check
pnpm release:build  # Build the 64-bit setup pair
```

For a 32-bit build, run `rustup target add i686-pc-windows-msvc` once, then:

```powershell
pnpm release:build --arch x86
```

The release process is described in
[`docs/release/RELEASING.md`](docs/release/RELEASING.md). Setup and hardware details are in
[`CONTRIBUTING.md`](CONTRIBUTING.md).

## How the project is organised

Invomanager uses a desktop shell, typed commands and a local database. The React interface never
talks to SQL directly.

| Path | Responsibility |
| --- | --- |
| [`crates/pos-core`](crates/pos-core) | Business rules, SQLite database, migrations, stock and cash ledgers, tax, customers, purchasing and audit journal |
| [`crates/pos-docs`](crates/pos-docs) | Documents, receipts, totals in words, translations and XLSX/CSV import-export |
| [`crates/pos-hw`](crates/pos-hw) | ESC/POS, Arabic raster output, label printers, scales, scanners, drawer and displays |
| [`crates/pos-server`](crates/pos-server) | LAN host, discovery, HTTP/WebSocket sync and main-PC behavior |
| [`crates/pos-license`](crates/pos-license) | Offline licence implementation; disabled in the free edition |
| [`crates/pos-license-cli`](crates/pos-license-cli) | Licence administration tooling |
| [`src-tauri`](src-tauri) | Tauri desktop shell, IPC commands, setup, updater, tray and print-host windows |
| [`src`](src) | React and TypeScript interface, translations and end-to-end test support |
| [`e2e`](e2e) | Playwright browser flows |
| [`docs`](docs) | Architecture, research, testing and release documentation |

The main technology choices are Rust, Tauri 2, SQLite, React 19, TypeScript and Vite.
Architecture details are in [`docs/STACK.md`](docs/STACK.md), and the historical feature
catalogue is in [`docs/01-MASTER-FEATURE-SPEC.md`](docs/01-MASTER-FEATURE-SPEC.md).

## Tests and quality checks

Before a pull request, run:

```powershell
pnpm check
```

It runs ESLint, TypeScript, Vitest, tooling tests, translation parity, format checks, Clippy and
Rust workspace tests. There are also Playwright end-to-end flows and golden output tests for
documents and hardware-related code.

## Contributing

The project welcomes bug fixes, translations, documentation, hardware reports and focused feature
work. Please read [`CONTRIBUTING.md`](CONTRIBUTING.md) before changing code.

- Use an issue or discussion to agree on larger changes.
- Keep money values integer centimes; never use floating-point amounts.
- Keep SQL out of the React interface; use typed IPC commands.
- Keep Arabic, French and English strings complete and equivalent.
- Add tests for money, tax, stock, purchasing or credit changes.
- Never add a fictive-invoice, hidden-stock or sales-deletion workflow.

Security reports must be private. Follow [`SECURITY.md`](SECURITY.md). Everyone follows
[`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md).

## Licence and trademarks

Invomanager source code is free software released under the
[GNU General Public License, version 3 or later](LICENSE).

“Invomanager” and the Invomanager logos are trademarks of the Invomanager team and are not covered
by the GPL licence grant. See [`TRADEMARKS.md`](TRADEMARKS.md).

## More information

- [Changelog](CHANGELOG.md)
- [Support](SUPPORT.md)
- [Security policy](SECURITY.md)
- [Governance](GOVERNANCE.md)
- [Contributing](CONTRIBUTING.md)
