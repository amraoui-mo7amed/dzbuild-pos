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

### Complete software function inventory

The sections below describe the implemented application surfaces. Availability may depend on
the signed-in user's permissions or the enabled activity module.

#### Setup and shop identity

- Run a first-launch wizard in Arabic, French or English.
- Enter the shop name, phone number and wilaya.
- Choose one of 25 shop activities.
- Choose the reel or IFU tax regime.
- Choose whether catalogue prices are entered HT or TTC.
- Create the first owner, PIN and local till terminal in one setup transaction.
- Allow the owner to defer account details and remain signed in under the
  setup flow.
- Edit the shop identity, fiscal identifiers and activity later.
- Store and change the shop logo.
- Configure the header, footer, terms, warranty text and bilingual layout.
- Configure whether a document shows delivery prices or a stamp box.
- Configure a receipt, invoice or document accent and A4/A5 paper.
- Configure the shop's fiscal nature and auto-entrepreneur card details.

#### Point of sale

- Open a direct sale screen or the restaurant floor.
- Search and add products, variants, services and composite products.
- Add weighed products and items identified by a PLU.
- Learn a barcode from a scanner and use keyboard-wedge scanners.
- Open a customer picker, attach a customer and apply customer prices.
- Preview taxes, discounts, stamp duty, points and payments before saving.
- Save a sale as one atomic transaction with journal, stock and cash entries.
- Hold, list, recall and discard a ticket.
- Record till events for supervised or audited sale flows.
- Return an entire sale or selected lines.
- Exchange items and add the replacement lines to the same return workflow.
- Preview return quantities and return reasons before validation.
- Reprint sale tickets and print the thermal receipt as a page or roll.

#### Product catalogue

- Create, edit, duplicate, archive, restore and search products.
- Manage Arabic, French and English names and optional references.
- Support stocked items, variant parents, variants, composite kits and non-stock services.
- Manage categories, units and tax rates.
- Assign selling prices, cost prices and minimum stock levels.
- Configure weighted products, PLU codes and till availability.
- Maintain several barcodes per product with barcode pack quantities.
- Assign multiple price levels and choose a default price level.
- Create variant grids and bulk-generate variant combinations.
- Edit or reprice many products in a previewed bulk operation.
- Add product images, pick an image from the PC, clear it or import an image batch.
- Maintain product break/ration templates used by vertical workflows.
- Generate the next EAN-13 code or product reference.
- Search products by code and maintain the complete product catalogue grid.
- Configure stock tracking and whether each product permits negative stock.
- View CMUP cost history for goods receipts and related stock movements.

#### Pricing and promotions

- Maintain fixed and active price levels.
- Preview a margin or price change before applying it.
- Show a pricing help tool for the selling-cost margin.
- Create, update, archive and list promotions.
- Use promotion presets and declaration/export tools.
- Apply promotions to compatible products or scopes according to the promotion rules.

#### Stock and warehouse operations

- Maintain several storage locations.
- View stock levels and movement history.
- Adjust stock with a reason such as correction, damage, loss, theft, expiry or own use.
- Rebuild stock levels from the ledger.
- Set minimum stock alerts.
- Receive, review and correct stock counts.
- Run regular or blind counts, by location or category.
- Scan items while counting and enter counted quantities or lot quantities.
- Start, continue, close or cancel a count.
- Import count data from a collector.
- Record lot quantities, expiry dates and FEFO-style expiry inspection.
- Register, search and link serial numbers or IMEI values.
- List serials that are available for sale or already linked.
- Transfer goods between locations and inspect transfer records.
- Run batch stock adjustments.
- Review low-stock items, expiry warnings and stock valuation.

#### Lots, expiry and devices

- Maintain lot records for each product.
- Inspect lot availability and expiry status.
- Track which lot was used by a movement or document.
- Use scan-based count lines for lot-controlled stock.
- Configure serial/IMEI tracking on supported products.

#### Customers

- Search, create, quick-create, edit and archive customers.
- Restore archived customers and block or unblock them.
- Find a customer by phone number or list customer documents.
- Store customer identity and customer-specific print language.
- Keep individual customers, companies and service customers in the customer directory.
- Open a detailed customer ledger and credit statements.

#### Customer credit and receivables

- Preview a credit sale before it is taken.
- Set an opening credit balance.
- Collect a credit payment.
- Print a credit receipt and the customer's statement.
- Export a statement to PDF.
- Adjust credit balances and view every credit ledger entry.
- List open credit items and overdue receivables.
- Run credit ageing and rebuild account balances.
- Verify stored credit receipts and their integrity.

#### Suppliers and purchasing

- Search, create, edit, archive and restore suppliers.
- Set supplier opening balances and adjustments.
- Record supplier payments and inspect payable entries.
- View supplier statements, ageing and total payables.
- Create draft purchase orders and mark them sent.
- Validate or cancel purchase orders.
- Partial-receive a purchase order against its open lines.
- Record goods receipts and supplier invoices.
- Record supplier returns.
- Track order status: draft, sent, partial, received or cancelled.
- View remaining quantities and cost history.
- Separate suppliers' own invoice references from internal document numbers.

#### Commercial documents

- Create, preview, save, search and validate drafts.
- Cancel a draft or turn a draft cart into a sale-oriented document.
- Convert a quote or proforma into a later commercial document.
- Create invoices from delivery notes or from till tickets.
- Link a document to its original sale.
- Offer a document cart and choose document lines.
- Preview which invoices or credit items are creditable.
- Create goods or financial credit notes against an earlier document.
- Maintain numbered tickets, invoices, proformas, quotes, delivery notes,
  credit notes, return notes, customer orders, purchase orders, goods
  receipts, supplier invoices and stock transfers.
- Use gap-free numbering for each applicable document type and fiscal year.
- Reprint documents and inspect hash-chain verification.
- View the document archive and document links.
- Configure mandatory legal mentions and tax wording.
- Print or export Arabic, French and English document layouts.
- Prevent alteration of validated documents and route corrections through
  returns or credit notes.
- Print warranties and export warranty documents.
- Run an Arabic-printing consumer-information guard.

#### Cash and shifts

- Open a cash session with an opening float.
- Record the cashier's paid-in, paid-out and safe-drop movements.
- Record till expenses by category.
- Reverse an expense and list expense totals.
- View the current cash session and its movements.
- Print X reports without closing the shift.
- Close a session with counted cash and a variance calculation.
- Run a close flow for an offline register.
- Generate, store and print Z reports.
- List cash sessions and verify closure records.
- Review cash by movement kind or payment method.
- Keep opening float, sales, refunds, expenses, credit collections and
  closing totals in the cash ledger.

#### Reports and fiscal views

- Open a dashboard and a permission-filtered report catalogue.
- Run dated or as-of reports for the selected period.
- Export all supported report outputs to XLSX or CSV.
- Sales reports: summary, products, categories, customers, cashiers,
  payment methods, period comparison, top products, discounts, returns,
  and detailed sales lines.
- Profit reports: period, product, category and profit-and-loss.
- Stock reports: slow movers, loss prevention, levels, valuation,
  low stock, expiry, movements and count variance.
- Purchasing reports: suppliers, products and supplier balances.
- Customer reports: balances, ageing and credit activity.
- Cash reports: sessions, movements, daily totals by method and expenses.
- Fiscal reports: promotion declarations, VAT by rate, deductible VAT,
  stamp duty, G50, IFU turnover, G9 suppliers and annual customers.
- Legal registers: sales register and purchases register.
- Export and verify the fiscal archive and its SHA-256 manifest.
- Pharmacy, restaurant, butcher, flexy, repair, delivery, loyalty,
  jewellery, staff and personal-data reports appear when their module or
  permission applies.

#### Audit and integrity

- View the complete audit journal in permission-filtered pages.
- Inspect the before-and-after history of a product or configuration.
- Verify the audit hash chain.
- Verify document and cash-closure hash chains.
- Trace purchases, stock movements and fiscal changes to the responsible actor.
- Redact sensitive information for users who do not hold the required view
  permission.
- Export the data archive with a table-of-contents summary and SHA-256
  manifest.
- Verify an existing archive directory or package before relying on it.

#### Imports and exports

- Open CSV, XLS, XLSX or ODS files.
- Preview a file before changing the database.
- Map source columns and run a dry import.
- Apply an import and generate an error report.
- Download an import template.
- List import jobs and undo or discard eligible jobs.
- Import products, customers, suppliers and stock using the import wizard.
- Export reports and lists to XLSX or CSV.
- Export customer statements and fiscal documents to PDF.
- Export the complete shop database or a complete backup file.
- Import a backup during setup or recovery.

#### Printing and labels

- Test and retry a printer.
- Open a connected cash drawer.
- Inspect printer status and run hardware diagnostics.
- Send RAW/ESC/POS output to Windows spooler, USB, TCP or COM.
- Render Arabic receipts as 1-bit raster where required.
- Print or save A4 and A5 documents as PDF.
- Print thermal receipts and document copies.
- Maintain label templates.
- Build, preview and print labels for selected products.
- Print weighed labels and label sheets.
- Export a label sheet to PDF.
- List stale labels and dismiss them.
- Configure TSPL and ZPL label-printer settings.

### Restaurant and kitchen

- Choose dining mode and manage dining rooms and tables.
- Open a table or counter ticket.
- Configure table shape and seating details.
- List the dining board and counter queue.
- Add, quantity-change, remove, edit and send ticket lines.
- Set waiter, customer and dining details.
- Transfer or merge tickets.
- Void a line or ticket with a void reason.
- Compensate a line with a reason.
- Preview a prebill and split a bill.
- Pay a restaurant ticket and print or reprint kitchen output.
- Configure kitchen stations and daily menu items.
- Maintain modifier groups and product-specific modifiers.
- Send lines to the kitchen and reprint kitchen tickets.
- Report restaurant sales by table or dining mode.

#### Pharmacy

- Attach pharmacy fields to products.
- Find equivalents and expiry-related product warnings.
- Check and apply Chifa/dispensing rules.
- Maintain the Chifa list for the shop.
- Record controlled-medicine register entries.

#### Butcher and production

- Maintain yield templates.
- Preview an estimated carcass cut or yield.
- Create and list yield runs.
- Record waste by quantity and reason.
- Review waste for a day or reporting period.

#### Flexy and mobile top-ups

- Maintain flexy operators and balances.
- Sell or purchase flexy lines.
- Record float purchases and operator commissions.
- View flexy ledger entries and flexy sales reports.

#### Deposits and repairs

- Quote, take or refund a deposit.
- List deposits by customer or status.
- Manage repair service tickets from intake to pickup.
- Create a ticket with a reference, customer and described fault.
- Display and filter the repair board.
- Change ticket status and assign a technician.
- Add or change parts and service lines.
- Produce a ready-for-pickup message.
- Complete pickup and handle uncollected-ticket follow-up.

#### Customer orders and appointments

- Create customer orders and track their status.
- Fulfil an order from a cart or take a payment.
- Mark an order ready, fulfilled or delivered.
- Close an order or keep a deposit.
- View a day's or month's appointments.
- Book and update appointments.
- Set an appointment status.

#### Wholesale and delivery rounds

- Configure wholesale prices and minimum-order rules.
- Create wholesaler packs.
- Create delivery rounds and add ordered stops.
- Start a round and report stop delivery or collection.
- Preview and close a round.
- Print route sheets and route labels.
- Create and load or unload a van sale.

#### Instalment sales

- Quote an instalment contract.
- Sign a contract and print or review it.
- Maintain a contract's guarantees and guarantee details.
- Collect scheduled payments.
- List contracts and their instalments.
- Identify overdue instalments and generate reminders.
- Produce reminder text and note each reminder sent.

#### Loyalty and vouchers

- Enrol or block a customer in a loyalty account.
- Look up a loyalty card and view points and account history.
- Redeem points and make loyalty adjustments.
- Sell gift or exchange vouchers.
- Quote voucher value for a sale.
- Look up or list vouchers and reprint a voucher.
- Apply voucher credit, gift cards or store credit in an eligible sale.

#### Jewellery

- Store piece-level jewellery details.
- Configure metal types and fineness.
- Maintain precious-metal price boards and price history.
- Recalculate or reprice jewellery.
- Create entries for the jeweller register.
- Produce the jeweller and jewellery-sales reports.

#### Staff

- Create employee profiles and employment information.
- Record staff advances, repayments and salary deductions.
- View staff ledger entries and shift history.
- Report employee commissions and advance balances.

#### Zakat

- Enter the shop's nisab and calculation inputs.
- Preview a Zakat statement.
- Save a calculation and list historical calculations.
- Print or review the Zakat statement.

#### Roles and users

- Create, update, deactivate and duplicate users.
- Set or change PIN codes.
- List available roles and create custom roles.
- Clone a role and assign or remove permissions.
- Duplicate a complete role/user template.
- Manage role-to-feature permissions with server-side command checks.
- Apply inactivity locking and session logout.
- Perform a manager override for a protected action.

#### Privacy and personal data

- Record or update customer consents and consent channels.
- Export a customer's personal data for an access request.
- Anonymise customer data while retaining necessary business records.
- Configure DPO details and contact information.
- View and export the personal-data processing register.
- Report personal-data access, exports and anonymisation events.

#### Licences

- View the current licence status.
- Activate an offline licence.
- Import a licence file.
- Remove a licence.
- Run the licence check locally without a network requirement.
- Keep the free edition with licence enforcement disabled through configuration.

#### Supermarket and department controls

- Apply a general-grocery or retail activity template.
- Configure department keys.
- Set and review regulated-product prices.
- Seed the applicable regulated staples.
- Match an item to a signed regulatory data pack.

#### LAN, network and data synchronization

- Run in standalone, host or till mode.
- Discover a host over mDNS or a local broadcast.
- Search for a host by address and join it with pairing.
- Create, display and cancel a pairing code.
- Pair a till with a token and optional pinned TLS.
- List, revoke and promote tills.
- Become the host or return to standalone mode.
- Restart the LAN service and review network/firewall status.
- Synchronize master data and pending transactions manually or automatically.
- Retry rejected transactions and inspect pending entries.
- Keep a local outbox and send idempotent transactions after reconnecting.
- Continue sales when the host or LAN is unavailable.
- Confirm a till closure with the host.
- Verify journals across linked tills.
- Export or forward host-only reports from a till to the main PC.
- Acknowledge and dismiss LAN notices.

#### Recovery and backup administration

- Open the backup status and list available backups.
- Create a manual backup and mirror it to a second location.
- Choose, clear or inspect a backup mirror.
- Detect removable backup drives.
- Copy a backup to a USB drive.
- Inspect and verify a backup before restoring it.
- Start a guided restore with database integrity checks.
- List recovery points and inspect their contents.
- Rejoin or promote a till after recovery.
- Start a fresh database from setup when explicit confirmation is given.
- Export or import the complete shop database.
- Check the database file's integrity.
- Back up automatically before migrations and updates.

#### Updates and diagnostics

- Check update status and available channels.
- Download an update and install it only under the allowed close-state rules.
- Download updates from a host and verify every package signature.
- Roll back or refuse an update according to the update policy.
- View app, OS, WebView2 and database diagnostic information.
- Export a diagnostic ZIP for support.
- Set log verbosity and read recent crash or startup information.
- Open support contact channels or support links.
- Run demo mode, enter or leave it and erase demo data.

#### Display and accessory settings

- Configure receipt, invoice and document paper/accent settings.
- Customize the till key map.
- Configure screen text size, theme and display options.
- Detect and choose connected monitors.
- Open, preview and close the branded customer display.
- Configure a VFD pole display and test a display frame.
- Show the current sale frame on pole/customer displays.
- Configure, detect and test a serial scale.
- Tare, clear tare or zero the scale.
- Read a stable weight and switch scale protocols/speeds.
- Configure scale items and export PLU data.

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

## Security and control

- PIN-protected sign-in and Argon2 password hashing.
- PIN lockout and manager override for protected operations.
- Eight built-in roles: owner, manager, cashier, storekeeper, waiter,
  technician, accountant and employee.
- Custom roles with trilingual names and grouped permissions.
- Server-side revalidation of every Tauri command, even if a UI route is hidden.
- System, user and terminal actors attached to audited writes.
- Tamper-evident document numbers and hash-chained audit records.
- Personal-data consent records and anonymisation workflows.
- Optional encrypted backups and Windows credential/DPAPI-backed secrets.
- HTTPS/TLS pairing and per-till pairing credentials on the LAN.
- Signed regulatory data packs and mandatory signature verification for updates.
- Controlled demo mode that keeps a clearly separated sample database.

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
