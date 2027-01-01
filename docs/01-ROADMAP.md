# BusinessLite Flutter — implementation roadmap

Date: 01-01-2027. Status: design baseline; no application code or runnable database yet.

## Product direction

One offline-first Windows application for real Indian counters, usable by a person who cannot read much English. Flutter + GetX is the chosen UI stack. SQLite is local. One product, one codebase, configurable business modules; no per-shop forks. Windows and Android are both product targets; iOS can be validated later. Start with INR and independent offline installations while shared data requirements are confirmed. Multiple businesses and locations remain scoped. Cross-device synchronization is a separate explicitly reviewed decision, not automatic because the UI code is shared.

Keep the existing WPF application and its database intact. Reference its current development commit [82cf817](https://github.com/dharmendra1031/BusinessLite/tree/82cf817baa72563823dc5c5dc2529c9409c4b73a), not outdated design documents alone. Use Anwaar Babjee as a real-shop workflow reference, not as a schema or industry-specific feature list. Fresh Flutter databases only; do not import, delete, or overwrite WPF/customer data.

## Technology choice

| Area | Decision |
| --- | --- |
| Desktop and mobile | Flutter stable; Windows x64 with standard runner and Android with standard host. Shared services with separate responsive layouts |
| UI/state | GetX for routes, feature controller lifecycle, bindings and reactive presentation; standard Flutter Material widgets/theme |
| Database | SQLite via sqflite_common_ffi on Windows and compatible sqflite DatabaseFactory on Android; common API, explicit bound SQL and transactions |
| Business rules | Dart services independent of widgets and GetX, port tested rules from WPF rather than copy UI or invent rules |
| Documents | Fixed Dart PDF templates and typed print DTOs, evaluated with pdf + printing; no runtime RDLC manipulation or embedded .NET report engine |
| Files | Local application data directory, backup to a separate selected location |
| Licence | Existing signed device/expiry contract is a compatibility target; prove verification and secure Windows key storage before production; no private signing keys in app |
| CI | Pinned Flutter SDK, lockfile, analyze, Dart tests, SQLite tests, Windows and Android integration tests/builds |

Start with stable versions after dependency and Windows build checks. GetX 4.7.3 was verified as the stable package on 01-01-2027; do not adopt a release candidate by default. See [GetX](https://pub.dev/packages/get), [Flutter Windows setup](https://docs.flutter.dev/platform-integration/windows/setup), [sqflite_common_ffi](https://pub.dev/packages/sqflite_common_ffi), [PDF](https://pub.dev/packages/pdf), [printing](https://pub.dev/packages/printing). Package compatibility with the chosen pinned SDK must be proven by a build, not assumed.

## Code organization

Use familiar feature folders. Only create files a feature actually needs.

```
lib/
  main.dart
  app/
    app.dart
    routes.dart
    theme.dart
    translations.dart
  core/
    database/
    session/
    money/
    printing/
    widgets/
  features/
    auth/
    business/
    products/
    pos/
    purchases/
    inventory/
    parties/
    cash_register/
    reports/
    settings/
test/
integration_test/
assets/
  database/
  fonts/ 
windows/
android/
```

For a normal feature: product_page.dart, product_controller.dart, product_repository.dart, product.dart, and a feature binding when routing needs it. Add a small service only for shared/transactional business rules. View displays state and forwards events; controller validates presentation input, invokes operations, handles loading/errors/focus; repository executes scoped SQL; service calculates and owns a unit of work. Use GetPage/Bindings and GetxController/Obx or GetBuilder selectively. Dispose feature controllers on departure/business switch; do not make cart/user controllers global permanent singletons. Keep a single application session and database service, pass immutable business/location/user context to every write, and check that context again before commit. GetX is not a financial or permission engine.

No API server, microservices, cloud account, event bus, message queue, generic repository, duplicate DTO/entity layers, code generator, or extra database tables without demonstrated need. No secondary WinForms/WPF/Dart applications in this repo. Avoid adding a second state-management framework. Do not place SQL or payment arithmetic in widget build methods.

## Ordered implementation

| Phase | Deliverable | Acceptance before advancing |
| --- | --- | --- |
| 0 | Documentation and reference inventory | All four documents reviewed; decisions listed; no application code |
| 1 | Windows + Android feasibility | Build/launch offline on both, actual SQLite read/write and exact arithmetic; basic desktop/mobile layouts; verify PDF and printer behavior separately; no real shop data |
| 2 | Database foundation | Fresh schema, constraints, seed units, transactions, version checks, business isolation; backup rules |
| 3 | Installation, sign-in, business setup | Safe developer commissioning, owner sign-in, shop type/module selection, one location, role checks |
| 4 | Shared UI shell | Navigation, theme, forms, keyboard, Hindi/English, responsive desktop and mobile layouts |
| 5 | Product/Unit/Category | Simple form, optional packaging/barcode/photo; search, price history, deactivation; 50k catalogue test |
| 6 | Billing-only POS | Cash, UPI, exact amount/change, 80mm receipt/reprint, invoice history; no stock/customer obligations if OFF |
| 7 | Customer and credit | Cash/UPI mixed, partial/full udhar, old balance collection, customer statement/khata; scoped credit permission |
| 8 | Inventory | Opening, adjustments, stock ledger, correct quantity/cost, blocked oversell for tracked goods; no movements for untracked |
| 9 | Purchase and suppliers | Cash/UPI/credit purchase, cost and optional price update, supplier due/payment, returns; partial receipt later if required |
| 10 | Returns/exchange | Original invoice, partial/full return, debt reduction/refund, payment methods, stock/restock, linked replacement |
| 11 | Cash book/closing | Opening cash, cash-only in/out, expenses, expected/actual/difference, historical business-date rules |
| 12 | Reports | Sales, stock, outstanding, cash and reliable profit; fixed A4/80mm templates with consistent headers |
| 13 | Optional branches/modules | Dependency checks, branch scope, stock dispatch/receipt; disabled features not queried or accessible |
| 14 | Production licence, recovery, installer | Device-bound signed licence, expiry, safe backup/restore, signed offline installation and update |
| 15 | Pilot acceptance | Real 4 GB PC and Android device, actual scanner/printer, low-literacy cashier rehearsal, full-year synthetic transactions, release decision |

Phases 1–15 are planned, not complete. Release the smallest usable billing-only product first only when its required safety and installer/physical gates pass; do not advertise the rest until tested. The full retail variant follows without duplicating its core.

## Decisions that must not be guessed

- GST and fiscal compliance require separately approved India scope; no claim of compliant tax invoices before that review.
- **Open product decision:** whether the mobile and PC apps operate independently, share one shop on the local network, or sync across internet/offline devices. Do not implement sync or claim shared stock until approved. Multi-PC shared stock, online/offline synchronization, live UPI settlement verification, restaurant tables/KOT, batches/expiry, clothing variants, serial/warranty and battery-specific commission/old-battery payout are out of initial scope.
- Confirm currency/rounding policies beyond INR, operator cost visibility, role permissions and any optional advanced module separately. Existing WPF INR full-cash round-off policy is the parity reference; do not silently change it.
- Flutter proof must resolve Windows printer behavior, offline app size/startup/RAM, signed licence compatibility and secure provisioning. If those fail, stop before a full rewrite rather than weakening safeguards.

Branch rule: main stays stable; all design/feature changes in development. One coherent commit per workflow; review code and exact commit's tests before progressing.
