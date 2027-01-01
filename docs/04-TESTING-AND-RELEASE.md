# Test plan and definition of done

No real customer databases, payment accounts or private keys in tests. Test fixtures synthetic and isolated. All application tests remain pending until implemented. Existing WPF CI is evidence for the reference only, not Flutter.

## Phase 1 proof: do before full build on Windows and Android

1. Windows x64 machine/runner: install pinned Flutter stable and Visual Studio C++ desktop build tools; flutter doctor -v, flutter analyze/test, flutter build windows, launch released folder against the test API and verify clear disconnected state. Record SDK/toolchain, executable size, cold/warm startup and process memory.
2. Android emulator and physical-device proof: build APK, connect to the same test API, verify responsive layout, keyboard/IME, file selection and camera barcode if enabled. Real authoritative database: constraints, bound parameters, foreign keys, rollback, concurrent writes, exact money, corrupt/missing DB handling. Create a sale on Windows and confirm it appears on Android; collect a due on Android and verify Windows reports and stock. Disconnect one client before/after commit and verify safe recovery. Disable the public internet while maintaining shop Wi-Fi and prove PC/Android continue posting against the local host. Reconnect from a separate network using approved encrypted remote access and verify the same live state.
3. One fixed sample A4/80mm PDF using packaged fonts; Windows driver and default printer behavior. Before treating printing as complete test actual 80mm USB/thermal and A4 hardware, paper size, 20 receipts and offline/reprint failure.
4. Benchmark on available Windows CI and a physical 4GB PC separately. Target proposed, not measured: responsive operator input and search p95 ≤ 250ms with 50k product listings, no long stalls on save, first useful window ≤ 5s cold on representative SSD. Record measured values and agree adjustments before release; compare with existing WPF reference under identical hardware/data, not marketing claims.
5. Check approved paired-client licence policy, authentication, server enforcement, token storage and device revocation. Verify signed licence where used; no broad bypass. No dummy production licence or broad developer bypass.

## Test layers

- Pure backend calculation tests for money rounding, exact conversions, pricing, allocations, due, refund and cash rules (boundary conditions, generated deterministic cases).
- Real temporary server database and API tests for every posting: assert exact rows, quantities, costs, paid/due, cash, voucher numbering, transaction rollback, idempotency; independent expected results, not identical production formula copied into assertion.
- GetX controller/widget tests for visible validation, state, disabled modules, loading and errors, focus, keyboard, screen sizes.
- Desktop integration via Flutter integration_test on Windows: input actual fields, save, reopen history, verify persisted result and printed PDF; not screenshots alone. Windows and Android CI use disposable databases; physical Android receipt printing is a separate acceptance gate.
- Physical machine acceptance: real cashier/owner, scanner, printer, low memory, Windows/Android install/update and server backup/restore. CI cannot certify physical hardware.

## Core acceptance matrix

| ID | Scenario | Must prove |
| --- | --- | --- |
| P01 | Name/PCS/price only, optional fields blank | One product, no dummy stock or category |
| P02 | 1 BOX=12 PCS and 1 BAG=50 KG; 2kg sale | Exact base ticks, valid per-unit rate; no duplicate stock |
| P03 | Decimal KG vs fractional PCS, leading-zero barcode, duplicate code | Correct validation; no wrong item auto-add |
| P04 | Price/used-unit changes, same item two rates | Old invoice unchanged, incompatible cart lines separate |
| S01 | Exact cash, larger note, UPI, Cash+UPI | Paid/change and cash-only drawer |
| S02 | Credit, part Cash, part UPI, split+credit | Correct named party and residual, no fake receipt |
| S03 | Multi-product and mixed units, discount when enabled | Header sum, quantities, rounding |
| S04 | Concurrent/double click, repeated request key | One invoice/payment/movement, same payload returns prior number |
| S05 | Crash before commit, after commit, print failure or unknown response | Rollback or recover exact prior invoice; no duplicate money |
| S06 | ₹x.00/.49/.50/.99, low value, non-cash | Reference round-off applied only when eligible; refund reconciles |
| C01 | Later customer collection, multiple invoices, split payment if allowed | Allocation ceilings, ledger, drawer, no new sales |
| C02 | Anonymous credit, overpayment, inactive party | Rejection without data change |
| I01 | Billing-only / tracked vs untracked item | Disabled modules skipped, no negative tracked stock |
| I02 | Opening, adjustment, sale, purchase, return | Exact quantity, source links, valuation and unknown cost |
| I03 | Two businesses/branches, stale session | No cross-scope access; correct stock/numbering |
| I04 | Windows and Android sell last tracked item simultaneously | One valid post, no oversell; shared inventory and unique invoice number |
| I05 | Windows posts a sale, Android collects/returns; disconnected/reconnect | Same live balances, one authoritative result; no false success |
| I06 | Public internet down, shop Wi-Fi/host remains available | LAN billing and stock remain correct |
| I07 | Remote phone on separate network; host offline; endpoint switch | Authenticated same installation; unavailable status; no duplicate post or cross-shop data |
| I08 | Unpaired/revoked client, wrong certificate or exposed DB port | Access denied, no DB port exposed or TLS bypass |
| B01 | Cash/UPI/credit purchase and supplier payment | Stock, payable, tender, price revision atomic |
| B02 | Partial PO receipt & purchase return when enabled | Cannot over-receive or double return |
| R01 | Partial/full return after credit or split sale | Original untouched, debt reduction, refund allocation, correct restock |
| R02 | Return after midnight / different day, wrong branch | Correct business date; old closing preserved; no wrong-location restock |
| R03 | Exchange equal/extra/less amount | Linked documents, exact net settlement, no duplicate stock |
| D01 | Opening cash, sale/refund, Cash In/Out, expense, close | Expected vs counted/variance; UPI excluded |
| D02 | Backdated expense/late correction | Selected business day and visible closing revision, audit |
| F01 | Daily/month/year sales, inventory, due, profit | Independent SQL totals, only posted data, unknown cost explicit |
| F02 | A4/80mm long product names, Hindi/English, dates, reprint | Accurate typed dataset/template, no second posting |
| A01 | Role bypass, disabled module direct access, wrong business | Deny service operation, no stale session writes |
| A02 | Tampered/expired/wrong-device licence, invalid clock, test mode release | No unauthorized posting; permitted read/recovery only |
| Z01 | Backup while active, corrupted backup, restore and restart | Verified staging and integrity, no original data loss |
| Z02 | Signed Windows/Android install/update/repair/uninstall as normal user | No overwrite or reset data/licence, no test tools/secrets shipped |
| V01 | 50k products, 365 days varied transactions, real Windows UI | Reconcile all sale/stock/tender/due/cash and sample real UI records |
| V02 | Untrained operator completes scenarios using mouse and keyboard | Record screenshots, clicks/time/errors; fix recurring confusion |

For all no-op/rejection cases also assert next sequence and untouched business state. Extend matrix when adding a feature. Full year synthetic volume is not a human usability or physical hardware test.

## Build and release discipline

One small coherent change, normal developer names and only necessary files. On each development PR/push run formatting, analyzer, unit and backend DB/API tests, Windows smoke and release build when relevant. Pin SDK and application lockfile; no generated logs/PDF/database backups, secrets, .env or private keys tracked. Include package/license review, supported Windows prerequisites, signed installer and executable, local API Windows service install/start/stop, client update, server backup verification. Bundle required DLLs/data/native dependencies; an EXE without its adjacent files is not an installer. Physical acceptance (4GB Windows RAM, Android phone, scanner, thermal printer) must be witnessed and recorded before public release. Never switch main or deploy automatically from CI. No claim of finished features based only on source, docs or green build.

Start test evidence per commit: what source changed, exact tests and actual outcomes, unresolved failures and physical-only checks. If no one tested an operator flow, mark pending and do not invent a pass.

## Reference documents

- [WPF current source](https://github.com/dharmendra1031/BusinessLite/tree/82cf817baa72563823dc5c5dc2529c9409c4b73a)
- [WPF cash round-off release gate](https://github.com/dharmendra1031/BusinessLite/blob/82cf817baa72563823dc5c5dc2529c9409c4b73a/docs/CASH-ROUND-OFF-RELEASE-GATE.md)
- [WPF low-literacy acceptance](https://github.com/dharmendra1031/BusinessLite/blob/82cf817baa72563823dc5c5dc2529c9409c4b73a/docs/LOW-LITERACY-CLIENT-UX-ACCEPTANCE-V1.md)
- [Flutter Windows build and distribution](https://docs.flutter.dev/platform-integration/windows/building)
- [Flutter integration testing](https://docs.flutter.dev/testing/integration-tests)

The [V2 UX matrix](06-UI-UX-AUDIT.md) extends acceptance to 68 design scenarios. Execute the actual UI and authoritative database effects before claiming any scenario passed. Historical screenshots are design mockups only.
