# Database and financial rules

Design baseline from [WPF Schema.sql at 82cf817](https://github.com/dharmendra1031/BusinessLite/blob/82cf817baa72563823dc5c5dc2529c9409c4b73a/src/BusinessLite.Core/Database/Schema.sql), including the later documented cash-round-off behavior. Reuse its logical model and names wherever compatible; do not copy a live database or blindly reuse older schema versions. The actual server DDL is a Phase 2 deliverable after the local SQLite host proof and both clients using the same backend. One authoritative database; no direct DB access from Flutter and no separate local ledger. Cache only non-authoritative reads/preferences if needed, never post money or stock in a client DB. Do not simulate synchronization by copying DB files.

## Reference table inventory

The source contains 27 CREATE TABLE statements, plus constraints, indexes and triggers. Retain responsibility and scope, not extra duplicate tables.

| Area | Table | Responsibility |
| --- | --- | --- |
| Installation | InstallationSettings | One installation identity and commissioning status |
| Security | Users | Unique username, password hash, active status, lockout/security revision |
| Business | Businesses | Type, currency, time zone, enabled modules and settings revision |
| Business | Locations | Business locations, default and printer preference |
| Security | BusinessUsers | Owner/Manager/Cashier membership, active and location scope |
| Security | UserLocations | Explicit location permissions |
| Audit | AuditEvents | Actor, business, action, target, recorded time, safe summary |
| Catalogue | Units | Standard units, dimension and quantity precision |
| Catalogue | Categories | Scoped optional category hierarchy |
| Catalogue | Products | Canonical product identity, name, brand, base unit, verified GTIN if applicable |
| Catalogue | BusinessProducts | Shop listing, own display name, category, SKU, price, stock flag and revision |
| Catalogue | ProductUnits | Base/alternate exact conversion, optional price override, lifecycle |
| Catalogue | ProductCodes | Scoped barcode/alias for product and unit |
| Parties | Parties | Customer/Supplier/Both/Owner role, contact, credit policy |
| Print | ReceiptProfiles | Versioned merchant/header/receipt layout snapshot |
| Transactions | Documents | Header, business/location/type, date, state, number, totals, request identity, party |
| Transactions | DocumentLines | Product/unit/price/conversion/quantity/discount/cost snapshots |
| Transactions | DocumentLinks | Header relation between sale, return, purchase, receipt, exchange or reversal |
| Transactions | DocumentLineLinks | Original quantity/value relationship between individual lines |
| Money | Payments | Actual settlement method and direction; not fictional credit |
| Money | PaymentAllocations | Allocation to original invoice; remaining balances |
| Inventory | StockBalances | Current scoped base quantity and known/unknown cost |
| Inventory | StockMovements | Immutable source-linked quantity/value movements |
| Cash | CashRegisterSessions | Open/count/close per register, business and location |
| Cash | CashRegisterMovements | Actual cash movement, signed, origin-linked |
| Numbering | NumberSequences | Scoped next number allocated inside posting transaction |
| Khata | KhataEntries | Supported independent party entries; not duplicate invoice/payment ledger |

Preserve numeric IDs, scoped composite foreign keys, unique scoped number and request key, one active base unit, one open register per scope. Use engine-appropriate strict data types, foreign keys, indexed scope/code/date/party, range/state/role checks and transaction isolation. For the proposed SQLite server enable foreign_keys on every connection, validate STRICT/WAL/busy timeout and serialized writes; if a future SQL Server transition is justified, enforce equivalent constraints and safe concurrent posting. Keep writes short. Do not use raw string-concatenated SQL. Validate all business rules at authoritative posting, not only in triggers. Create fresh authoritative schema version 1 after reviewing WPF v9 + v10 round-off contract; no legacy migration work, no automatic recreation after release. Store version, validate all schema objects, back up before any later change. No customer credentials or test fixture data in public repo.

## Exact values

Initial INR currency: integer paise for money; integer base-unit ticks with exact per-unit precision (e.g. KG 1000 ticks, PCS integral). Use integer/BigInt intermediate arithmetic where necessary, validate bounds before DB write, never use double/REAL for amounts or stock calculations. Store UTC audit timestamps separately from local business date (ISO yyyy-MM-dd). Display dd-MM-yyyy and 12-hour time where needed. Use business time zone for reports, not PC locale.

The WPF reference defines merchandise net = subtotal − explicit discount; payable may differ by signed RoundOffPaise for eligible full-cash INR sales. Quote and post the same calculated value. Preserve the reviewed cash-only policy: nearest rupee, no positive sale rounded to zero; exact UPI, mixed, credit, later collection and exchange-credit settlement. Confirm the below-50-paise treatment from existing code/tests before enabling. Refund rounded cumulative delta against original policy; a full return equals original paid payable, not a new round of the current price. Fresh Flutter design may include the approved column from the start. Never retroactively change an invoice.

## Product/unit rules

Default PCS, selectable KG/LTR/MTR/CUP and standard list. Name and base unit required; selling price optional until actual sale requires a valid positive rate. No mandatory SKU/barcode/category/brand/photo/supplier/cost. Blank is not zero. Optional alternate conversion in plain words: 1 BOX = 12 PCS, 1 BAG = 50 KG. Derived pack price = base price times factor, with a permitted explicit per-unit override. One inventory balance in base units; never independent KG/BAG stocks. Mixed-unit sale reduces exact summed ticks. KG can accept decimal quantity, PCS normally cannot. Do not overwrite used base unit or conversion; retire/replace alternate units without changing historical snapshots. Preserve barcode leading zeros, distinguish verified GTIN from internal code, reject ambiguous/duplicate active identifiers, retain historical identity. Master price changes never rewrite posted documents. Track stock per product only when Inventory ON. Cost from actual purchase/opening and valuation, unknown explicitly unknown; no fabricated margin. If a future master cost option is required, review separately.

## Customer/payment scenario truth table

Illustration with a ₹1,000 sale and no rounding adjustment. Each successful row produces one sale, and stock reduces once if tracked.

| Customer | Actual payments | Due | Cash drawer delta (if enabled) |
| --- | --- | --- | --- |
| Walk-in exact cash | Cash 1,000 | 0 | +1,000 |
| Gives 1,200 cash | Cash applied 1,000; change 200 | 0 | +1,000 |
| UPI | Confirmed operator receipt 1,000 | 0 | 0 |
| Cash + UPI | Cash 400, UPI 600 | 0 | +400 |
| Named full credit | None | 1,000 | 0 |
| Partial cash | Cash 400 | 600 | +400 |
| Partial UPI | UPI 400 | 600 | 0 |
| Cash + UPI + credit | Cash 400, UPI 200 | 400 | +400 |
| Later cash 200 on due 400 | Allocation 200, no new invoice | 200 | +200 |
| Later UPI 200 on due 200 | Allocation 200, no new invoice | 0 | 0 |

Never represent credit as a payment mode that creates a receipt. No anonymous credit. Payment allocations cannot exceed original due; no duplicate tender, negative or unconfirmed UPI entry, or fake change for UPI. Multiple invoice collection can be a single operator workflow only when settlement allocations reconcile per invoice. User enters actual receipt confirmation; no automatic bank verification while offline.

## Posting contract

- Scope every request to business/location/user, settings and session revision. Validate licence, enabled modules, authorization and prices/units, active party, inventory and appropriate cash session.
- Request key generated and retained before first submit; canonical payload hash. Same scoped key + payload returns committed invoice; mismatch rejected. Pending state can be recovered without a second sale after power loss/network/printing failure. Both clients use the same server-side idempotency/number allocation. In a lost response keep cart and request key; query authoritative status before allowing another collection. A disconnected client may keep an unpaid draft, not confirm a sale or reduce stock.
- Recalculate cart and totals at posting. If price changed, show explicit confirmation; distinct quantity/unit/price/discount snapshots do not silently merge. Allocate invoice number, header, lines, actual payment, allocations, inventory and cash movements atomically. Roll back all on failure. Printing after commit from stored snapshots; reprint never reposts.
- Customer due = posted payable minus actual effective receipt/credit allocations, not a separate manually maintained total. Supplier payable is distinct. Cash-only movements affect drawer; UPI and credit do not.
- Return references original paid sale and line; cumulative eligible quantities and amounts enforced. Use original discounts/units, restock only accepted goods where stock policy permits, reduce due first, then actual authorized refund or valid credit. No duplicate refund. Exchange is linked return + new sale + net tender, atomic. Original invoice read-only.
- Direct purchase posts document + paid/payable + stock and cost when enabled. Price update only explicitly selected, allowed and within same transaction. Receiving against PO cannot exceed outstanding quantity or post twice. Supplier returns use original costs and correct payable/refund. Transfers use dispatch/actual receipt, no fake inventory; conserve qty/cost.
- Cash close = opening cash + actual cash sales/collections/deposits − cash refunds/payouts/withdrawals/expenses. Expected, counted and variance distinct; no UPI in drawer. Normal no-difference closing has no mandatory reason; discrepancy or amendment needs reason/permission and audit. Backdated paid expenses use actual selected payment day, not entry clock; preserve a posted close and show revision needed, never silently rewrite it. Expense storage and policy must be finalized against existing cash/party model before coding; no arbitrary new table.
- Reports derive from posted immutable source and signed reversals; exclude drafts/cancelled. Sales net, tender totals, cash drawer, expenses and profit are distinct metrics. Use known cost only; no false profit if unknown. Date/branch filters and totals must reconcile to independent queries.

## Security and recovery

Hash passwords with a vetted password-hashing scheme and per-user salt, retain lockout, no hard-coded admin or bypass. Scope permissions at service level including stale window/session. Owner/admin may see cost where authorized; customer receipt never shows internal commission/cost. User photos and data remain in authorized backend storage; neither public assets nor client caches may leak shop records. Require authenticated API, scoped access and secure transport. Do not log sensitive values. Licence verification keys may be public-only; issuance private keys never distributed. Installer cannot overwrite DB or reset licence state. Back up the authoritative database consistently (SQLite using its supported backup procedure including WAL, or SQL Server verified native backup as selected), product photos and required metadata; verify checksum, integrity, foreign keys and financial balances, restore into staging before authorized atomic replacement; never overwrite live data by default.
