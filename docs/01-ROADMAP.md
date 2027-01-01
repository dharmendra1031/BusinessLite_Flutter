# BusinessLite Flutter — implementation roadmap

Date: 01-01-2027. Status: design baseline; no application code or runnable database yet.

## Product direction

One product for real Indian counters, usable by a person who cannot read much English. Flutter + GetX is the chosen UI stack for both Windows and Android; iOS may be validated later. Owner decision 01-01-2027: both apps must show the same live invoices, stock, customer and supplier balances. One authoritative backend API and database, no independent local financial posting; INR initially. Multi-business/location scoped. Owner additionally selected both LAN and internet access on 01-01-2027. Proposed V1 topology is one shop Windows host running the authoritative API and local DB. PC/phone on the same Wi-Fi reach it locally, even with the internet off. Remote clients reach that same backend through approved authenticated encrypted connectivity. Remote access requires the host and internet online; disconnected clients retain drafts but cannot finalize financial transactions.

Keep the existing WPF application and its database intact. Reference its current development commit [82cf817](https://github.com/dharmendra1031/BusinessLite/tree/82cf817baa72563823dc5c5dc2529c9409c4b73a), not outdated design documents alone. Use Anwaar Babjee as a real-shop workflow reference, not as a schema or industry-specific feature list. Fresh backend database only; do not import, delete, or overwrite WPF/customer data.

## Technology choice

| Area | Decision |
| --- | --- |
| Desktop and mobile | Flutter stable; Windows x64 with standard runner and Android with standard host. Shared services with separate responsive layouts |
| UI/state | GetX for routes, feature controller lifecycle, bindings and reactive presentation; standard Flutter Material widgets/theme |
| Backend | One ASP.NET Core Web API hosted on the shop's always-on Windows PC; reuse tested C# business logic where compatible. One background host service is justified so mobile can work while desktop Flutter UI is closed |
| Database | One local SQLite database owned exclusively by the API host, using bound SQL and transactions. Validate concurrency and reliability before finalizing engine; SQL Server only if measured demand justifies it. Never use a shared network DB file or expose database ports |
| Business rules | Authoritative C# services independent of controllers and UI; Flutter uses API results/quotes and light presentation formatting, not a second financial engine |
| Documents | Fixed Dart PDF templates and typed print DTOs, evaluated with pdf + printing; no runtime RDLC manipulation or embedded .NET report engine |
| Files | Authorized local server data folder; client cache/preferences only, verified backup outside host data folder |
| Licence | Revisit installation/device policy for paired PC/mobile use before release; existing signed expiry contract is reference. Server enforces authorization, no private signing keys in clients |
| CI | Pinned Flutter SDK, lockfile, analyze, Dart tests, backend DB/API tests, Windows and Android integration tests/builds |

Start with stable versions after dependency and Windows/Android build checks. GetX 4.7.3 was verified as the stable package on 01-01-2027; do not adopt a release candidate by default. See [GetX](https://pub.dev/packages/get), [Flutter Windows setup](https://docs.flutter.dev/platform-integration/windows/setup), [PDF](https://pub.dev/packages/pdf), [printing](https://pub.dev/packages/printing). Package compatibility with the chosen pinned SDK must be proven by a build, not assumed.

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
    api/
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
  fonts/ 
windows/
android/
server/
  BusinessLite.Api/
  BusinessLite.Tests/
```

For a normal feature: product_page.dart, product_controller.dart, product_repository.dart, product.dart, and a feature binding when routing needs it. Add a small service only for shared/transactional business rules. View displays state and forwards events; controller validates presentation input, invokes operations, handles loading/errors/focus; Flutter repository calls scoped API endpoints; backend service calculates and owns the database transaction. Use GetPage/Bindings and GetxController/Obx or GetBuilder selectively. Dispose feature controllers on departure/business switch; do not make cart/user controllers global permanent singletons. Keep a single app session and API client. Server derives authenticated user and validates authorized business/location against the request before each write and commit. GetX is not a financial or permission engine.

One backend API host (including local Windows service and secure remote access) is necessary for shared live data. No separate cloud transaction DB, microservices, extra worker, event bus, message queue, generic repository, multiple ORM stacks, duplicate financial engines, code generator, or extra database tables without demonstrated need. No secondary WinForms/WPF/Dart applications in this repo. Avoid adding a second state-management framework. Do not place SQL or payment arithmetic in widget build methods.

## Ordered implementation

| Phase | Deliverable | Acceptance before advancing |
| --- | --- | --- |
| 0 | Documentation and reference inventory | All five documents reviewed; decisions listed; no application code |
| 1 | Windows + Android feasibility | Build/launch both clients against one isolated API; concurrent writes and exact arithmetic; basic desktop/mobile layouts; verify PDF/printing and disconnected recovery; no real shop data |
| 2 | Database foundation | Fresh local server schema, constraints, seeded units, authenticated API, transaction scope, LAN operation, concurrency and backup rules |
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
| 14 | Production licence, recovery, installer | Approved shared-product licence, expiry, secure pairing/auth, remote access proof, server backup/restore and signed Windows/Android installation/update |
| 15 | Pilot acceptance | Real 4 GB PC and Android device, actual scanner/printer, low-literacy cashier rehearsal, full-year synthetic transactions, release decision |

Phases 1–15 are planned, not complete. Release the smallest usable billing-only product first only when its required safety and installer/physical gates pass; do not advertise the rest until tested. The full retail variant follows without duplicating its core.

## Decisions that must not be guessed

- GST and fiscal compliance require separately approved India scope; no claim of compliant tax invoices before that review.
- **Confirmed:** same live data in Windows and Android, both same-shop LAN without internet and remote internet access. See [shared-data connectivity](05-CONNECTIVITY.md). Remote access while the shop host is turned off would require a different cloud/sync architecture and is not promised. Separate offline posting/sync is not approved. Live UPI settlement verification, restaurant tables/KOT, batches/expiry, clothing variants, serial/warranty and battery-specific commission/old-battery payout are out of initial scope.
- Confirm currency/rounding policies beyond INR, operator cost visibility, role permissions and any optional advanced module separately. Existing WPF INR full-cash round-off policy is the parity reference; do not silently change it.
- Flutter proof must resolve Windows printer behavior, app size/startup/RAM, signed licence policy for both clients and secure provisioning. If those fail, stop before a full rewrite rather than weakening safeguards.

Branch rule: main stays stable; all design/feature changes in development. One coherent commit per workflow; review code and exact commit's tests before progressing.
