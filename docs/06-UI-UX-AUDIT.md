# BusinessLite UX audit V2 and real-shop scenario matrix

Date 01-01-2027. Reviewed all 19 initial desktop/Android mockup images, their workflow contracts, and the 50 revised visual screens. This is a design-evidence audit, not a running Flutter app, SQL test, human usability study or proof of hardware support. No production code changed.

## Findings and revisions

| Finding | Evidence in V1 | V2 decision |
| --- | --- | --- |
| 1. Sales vs receipts not clearly distinguished | Dashboard and sales report totals | Today's sales by invoice date; receipts by payment date; outstanding all dates labelled separately |
| 2. Too much product setup | Product editor preview panel and opened pack details | One simple form with PCS default; barcode/brand/photo/alternate unit optional; stock not required for billing-only shops |
| 3. Pack conversion jargon | Product editor | Plain 1 BAG = 50 KG with calculated price and one base balance; protect used units |
| 4. Catalogue items indistinguishable without reading | Desktop/mobile POS identical generic icons | Distinct illustrative product cues; optional actual photos; list/search/barcode for large catalogue |
| 5. Mixed payment not visible | POS and mobile payment only three choices | Explicit Cash, UPI, Credit, Mixed in the same payment workflow |
| 6. Cash/change extra navigation | Desktop exact cash save but change needs another screen | Cash amount and automatic change directly in desktop cart; one final Save & Print for exact cash |
| 7. Unit and quantity edits hard to discover | POS rows had minimal +/- | Editable qty/units and remove; decimal KG input, whole PCS, distinct unit/price lines |
| 8. Credit ambiguity | Payment has no clear reason for customer selection | Named customer required only when due remains; paid and due shown separately |
| 9. UPI is not verified by offline app | Earlier payment example could imply settlement | Explicit actual payment confirmation; no automatic gateway claim |
| 10. Printer and posting failure not separate | Mobile text implied saved before clicking | Bill saved/reprint state and separate unknown-response recovery; no collect or post twice |
| 11. Frequent returns require finding original | V1 only a return screenshot | Single Previous Invoices search → open → reprint, collect, return; posted original remains immutable |
| 12. Customer collection across existing bills missing | Customer accounts screen only showed single action | One reusable receipt form with cash/UPI, computed outstanding and proposed oldest-first allocation editable by authorized user |
| 13. A credit purchase allowed an optional supplier label | Purchase mockup | Supplier mandatory when due remains; optional only for approved fully paid purchases |
| 14. Missing opening and correction flows | Current stock | Explicit opening and physical count adjustment, base units, unknown cost shown; no fake sale/purchase |
| 15. Actual counted cash prefilled with expected | Day closing screen | Opening defaults to 0 editable; actual count blank and must be entered, difference initially unknown; no mandatory normal notes |
| 16. Cash/noncash expenses and historical dates | Cash close only total | Expense method/date, separate cash book, cash effects only for cash; revision warning for already-closed date |
| 17. Mobile can accidentally navigate mid-sale | Global tabs persisted during checkout | Hide global tabs during active cart/payment; controlled Back keeps draft |
| 18. Connection health unreadable on lost response | Local status always healthy | Explicit disconnected status, preserved cart, Check bill status; no new posting until definitive result |
| 19. Setup and role visibility incomplete | Login/settings only | Shop setup, selected modules, staff/role, pairing, backup/restore previews; disable inapplicable UI and reject API calls |
| 20. Visual policy could diverge | Fixed desktop/mobile frames | Same palette, label semantics and monetary hierarchy; validate 1024×768, DPI, small phones, Hindi/English, focus and real touch targets during actual build |

The design includes illustrative product icons and a non-scannable barcode illustration. Implement real barcode rendering from validated data only. All amounts and shop examples are synthetic. The V2 screens are states of existing modules and shared popups, not a requirement for 50 separate routes or duplicate forms.

## Screen coverage

| Flow group | Reviewed/revised mockups | Design disposition |
| --- | --- | --- |
| Install/login/shop | 13 login, 27 business setup, 28 module choice, 37 users | Role and module scope; production license/pairing acceptance still required |
| Dashboard | 01 desktop, 14 phone | Clear sales vs receipt date and total due |
| Catalogue | 02 list, 03 editor, 03b units, 18 phone, 29 category, 30 barcode | Simple default form; advanced options hidden until needed |
| Sales | 04 POS, 05 payment, 05b history, 05c uncertain, 05d saved/reprint, 15/16/17/17b/20/26 mobile | One-click exact cash on PC after item selection; other flows require only applicable actions |
| Parties | 07 customers, 07b receipt, 07c supplier payment, 21 phone receipt, 33 supplier list | Scoped balance and transparent allocations |
| Purchase | 06 desktop, 22 phone, 36 return | Actual received/settled quantity and cost; PO/partial receive behind optional module |
| Inventory | 08 stock, 08b opening, 08c adjustment, 23 phone, 34 ledger, 35 transfer | One base quantity, location scope, transfer receipt required |
| Cash/expense | 09 close, 09b expense, 19 mobile close, 25 mobile expense, 31 opening, 32 cash book | Actual cash only; no fake payment, before/after closure revision |
| Returns | 11 desktop, 24 mobile | Linked original invoice, due first and authorized actual refund |
| Reports | 10 desktop, 40 mobile | Date and scope consistent, A4/80mm/exports tied to saved data |
| Settings/recovery | 12 settings, 38 backup, 39 mobile menu | Authorized device and data recovery; use one database |
 
## Operator scenario matrix (design requirements, tests pending)

Use one scenario fixture per row (or an explicit sequence), independent expected calculations, and actual Windows + Android UI acceptance. Do not certify business rules from this design document alone. Earlier user decision: shared live data, local LAN with WAN down, remote secured tunnel when host online.

| ID | Customer or business scenario | Operator flow / required outcome |
| --- | --- | --- |
| C01 | Walk-in exact cash | Scan/tap item, Save & Print; one bill, applied cash = payable |
| C02 | Cash gives larger note | Enter received, show change (365 from 500 = 135), drawer +365 |
| C03 | Cash too little, credit disabled | Show shortage and block post; cannot silently make udhar |
| C04 | Full UPI | Confirm payment received, zero drawer cash |
| C05 | UPI unpaid/fails | Clear not confirmed; do not post paid |
| C06 | Named customer fully paid | Select customer optional, no false due |
| C07 | Full udhar | Require valid named customer and credit permission, zero receipt |
| C08 | Partial cash + due | Paid/due computed; due persists on same invoice |
| C09 | Partial UPI + due | Confirmation required, cash zero, due persists |
| C10 | Cash + UPI full | Two actual tender amounts equal payable |
| C11 | Cash + UPI + udhar | Example 365 = 100 cash + 165 UPI + 100 due |
| C12 | Multiple units on same bill | PCS + BOX / KG + BAG using exact snapshots |
| C13 | Loose weight | 250 g or 2.250 kg exact quantity; no invalid PCS fractions |
| C14 | Same item purchased at two selling rates | Distinct compatible cart lines; permission for negotiated rate |
| C15 | Explicit line/bill discount | Only when configured, correct amount and authorization |
| C16 | Cash round-off | INR full-cash policy only, actual applied amount and change match |
| C17 | ₹0 or missing price | Prompt for valid price, no blank interpreted as free |
| C18 | Unknown/duplicate barcode | Do not auto-add wrong item; clear search result |
| C19 | Out-of-stock tracked item | Reject at server; show available; no silent oversell |
| C20 | Billing-only shop | Inventory OFF; no stock load/movement; simple cash sale |
| C21 | Customer interrupted and another arrives | Optional Hold if enabled; resume same unpaid cart, no stock/payment yet |
| C22 | Customer changes mind before save | Remove or edit line; no financial posting |
| C23 | Customer asks for duplicate receipt | Find old invoice → reprint only |
| C24 | Printer fails after committed bill | Show saved invoice number, reprint; no duplicate |
| C25 | Lost response after pressing Save | Keep original request/cart; check committed status; no second collection |
| C26 | Customer pays old invoice cash | One receipt allocation; no new sale, cash increases |
| C27 | Old due paid UPI | Correct allocation, zero drawer cash |
| C28 | Customer pays two invoices | Proposed oldest-first allocation or selected invoices; confirm total |
| C29 | Payment exceeds due | Reject by default; advance/unallocated credit requires approved policy |
| C30 | Full return from paid cash sale | Original linked lines; exact eligible cash refund + stock if accepted |
| C31 | Partial return from credit sale | Reduce due first; no fake refund |
| C32 | Partial return from mixed paid/due sale | Original price/discount, residual due and approved refund methods |
| C33 | Damaged returned item | Do not restock as sellable; authorized reason and disposition policy |
| C34 | Exchange equal value | Linked return and replacement sale; zero net receipt if equal |
| C35 | Exchange extra/less value | Correct actual residual payment/refund, no unlinked entries |
| C36 | Attempt return beyond sold qty | Reject, preserve original |
| C37 | Different-day refund | Refund on actual payment day; original historical closing intact |
| C38 | Return by unavailable original branch | Reject unless approved branch policy; no cross-location stock mistake |
| B01 | Create shop billing only | Product/Unit/Billing only; no inventory/credit panels |
| B02 | Configure purchase-only or full retail | Show eligible menus and dependencies; no unused processing |
| B03 | Simple product (Samosa ₹10 per PCS) | Three visible inputs, category optional |
| B04 | Pack conversion (Rice 1 BAG=50 KG) | One base stock, exact derived price, optional override |
| B05 | Price or unit changes after sale | Historical document unchanged; used unit version retained |
| B06 | Opening stock with unknown cost | Real quantities; unknown distinctly labelled, no fabricated profit |
| B07 | Direct cash/UPI purchase | Cost and stock + payment atomically when enabled |
| B08 | Credit purchase and partial supplier payment | Named supplier due, real payment, no fake purchase receipt |
| B09 | Supplier later payment across invoices | Scoped allocation and actual cash/UPI, no new purchase |
| B10 | Purchase return | Original qty/cost, supplier due/refund, stock decreases |
| B11 | Partial PO receiving if enabled | Receive actual qty; prevent over-receipt and duplicate receipt |
| B12 | Physical stock count variance | Adjustment vs current stored qty, explicit source/reason |
| B13 | Branch transfer if enabled | Dispatch and actual destination receipt; conserve stock; no self-transfer |
| B14 | Opening cash (zero/nonzero) | Editable 0.00 default; actual starting money not sales |
| B15 | Cash receipt/deposit/withdrawal | Only actual cash changes drawer; linked reason |
| B16 | Cash vs UPI expense | Only cash reduces drawer; both report actual expense method |
| B17 | Backdated expense | Selected payment date; audit current entry date; prior closing revision visible |
| B18 | Exact day closing | Enter actual counted amount; difference zero; normal notes optional |
| B19 | Day closing shortage/excess | Explicit discrepancy and reason; no auto-match expected |
| B20 | Revised closed day | Authorized revision, retain old close; visible changes |
| B21 | Daily/month/year reports | Sales, receipts, dues, cash and known profit independently reconciled |
| B22 | Print A4/80mm, long names, Hindi | Fixed templates, proper saved bill fields; test actual printer |
| B23 | Cashier vs owner, direct route/API | Revalidate permissions, no cross-shop or cost exposure to unauthorized role |
| B24 | Module switched OFF while open obligations | Guard transition, preserve history, no hidden obligations |
| B25 | Two devices same shop live | Windows sale visible in Android, Android payment visible PC |
| B26 | Sell last tracked unit simultaneously | One valid post, unique numbering, no negative stock |
| B27 | WAN drops with LAN intact | Continue against same local authority |
| B28 | Remote phone with shop host off | Unavailable, no alternate financial write |
| B29 | Backup, restore, corrupt or stale data | Verify in staging, authorized replacement only, preserve original |
| B30 | Device revocation/invalid licence | Reject writes; recover authorized data safely |

68 scenarios above (38 customer + 30 business). They cover the currently approved retail domain, not every possible industry. They are acceptance cases, not executed tests. Additional specialized GST, restaurant KOT, expiry/batch, serial/warranty, battery-specific flows and independent offline multi-device posting remain separate decisions.

## Common controls and safeguards

Reuse layout components, date field format dd-MM-yyyy and 12-hour time, clear status, focused keyboard order, same receipt/return/payment popup concepts. Minimum interaction after item selection: exact cash one final click on PC; cash change enters amount then Save; UPI confirm actual receipt then Save; full/partial credit requires named customer; mixed payment has one applicable settlement view. These are target flows, not measured click counts. Reconcile all methods, supplier balances, customer dues, stock and cash drawer via one API and database. No speculative extra module/table or AI-specific abstraction.

Before coding, approve visual direction and the remaining policy proposals (oldest-first collection, optional hold, expense storage, role/license and remote transport). Actual builds must prove dynamic screen states, keyboard, accessibility, translations, print, 4 GB PC, Android, all 68 scenarios and high-volume reconciliation. Do not mark them passed until executed.
