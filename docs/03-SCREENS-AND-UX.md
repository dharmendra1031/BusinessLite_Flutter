# Screen and UI specification

Goal: one premium, quiet, readable Windows desktop and mobile product, familiar to a cashier with limited literacy. Anwaar Babjee's simple operator flow is the reference, not its entire industry-specific form. Hindi and English are first-class; short recognizable labels and icons with text, never color alone. No duplicate navigation or unnecessary forms.

## Visual system

Use a common dark navy sidebar, neutral light content, high-contrast text, large primary money amounts, restrained status colors and the same button style, field height, spacing, typography and footer in every screen. Standard Flutter Material controls; one theme, no custom design framework. 44px-ish touch targets for frequent actions, readable grid cells, visible focus and disabled explanation. At 1024×768, 1366×768 and common DPI, and on narrow Android phone screens, no clipped totals or nested vertical scrolls. Phone navigation uses a compact task list or drawer, not a full desktop sidebar. Use one content scroll, fixed save/payment footer, responsive catalogue/cart. Keyboard scan/search and visible selection; Enter advances, arrows navigate, Esc closes popup, F2 search/F8 pay where safe. Never intercept text input or make Enter post twice. Screen-reader labels, focus restore and tab order tested. Optional fields marked optional; mandatory only when truly required. Hindi/English textual labels; user need not memorize shortcuts.

## Screen catalogue

| Area | Screens / entry | Expected operator flow |
| --- | --- | --- |
| Start | sign-in, licence/setup (technician only), business/location selection | Choose own shop, then authorized dashboard; no developer jargon |
| Setup | business details, shop type dropdown, module switches, user/role, receipt information | One simple wizard, relevant fields only; existing owner selection; scope/permissions checked |
| Dashboard | today's sales, receipt, cash, due, stock alerts if enabled | Large New Bill, Purchase, Receive Payment, Cash Book; no zero/noise widgets |
| Products | Product register, add/edit form, optional unit, category, photo, barcode | Search exact code/name; Save and return to list; no automatic merge |
| POS | product grid/list, cart, payment popup, previous invoices | Scan/tap items, price/qty, total, Pay, Save & Print; clear bill saved/print status |
| Customers | list/details, statement/khata, receipt | Named customer only for credit; see due; collect with amount/method, one save |
| Suppliers | list/details, statement, payment | See payable and linked purchase; one payment form, no unapproved netting |
| Stock | opening, current stock, stock ledger, adjustment, transfers if enabled | Shop/product/qty; no artificial opening records; history and reason for correction |
| Purchases | direct purchase, history, purchase return, optional PO/receipt | Select supplier/items, units/cost, paid/due, Save or Save & Print; no fake PO |
| Sales returns | from existing invoice detail, history | Original line, qty, auto quote, restock choice as permitted, approved settlement and one confirm |
| Cash | open cash, cash in/out, close day, history | Default opening 0.00 editable, notes optional; large expected/actual/difference |
| Reports | sales, purchases, stock, customer/supplier due, cash, profit where reliable | Dates, shop filters, summary/details; preview/print/export; no blank pages |
| Settings | language, printer, shop details, backup/restore, authorized module/roles | Practical technician controls separated from everyday cashier |

Both apps read the same live balances and invoice history from the shop API over LAN or the approved secure remote connection. Show simple connected/local/remote/disconnected indicators. Client switches endpoints only after verifying the same installation identity; never connect to a different shop by guessing. Show clear connection status and refresh affected screens after posting, especially on the other device. Preserve the cart if disconnected; disable posting with a plain explanation until the server is reachable. No fabricated success. Only show allowed modules and routes. No battery warranty/old battery/commission in general product master unless explicitly approved for a battery module. Do not advertise unsupported capabilities.

## Product Master exact first form

```
Product name *                 [___________________]
Unit *                         [PCS          v]
Selling price (optional)       [_____________] per PCS
Maintain stock                 [ ]  (only when inventory enabled)

+ Add selling unit (optional)      [BOX v]  1 BOX = [12] PCS
+ Category / brand (optional)
+ Barcode / item code (optional)
+ Photo (optional)

                     [Cancel]  [Save]
```

Base stock unit default PCS; KG, LTR, MTR, CUP and other configured standard units in one dropdown. User should not open another unit management page to enter a simple pack. Advanced exact conversion only if genuinely needed; don't show numerator/denominator for common units. Existing product unit identities and posted history protected. Stock ON defaults according to relevant shop configuration; stock balance and actual cost entered via opening/purchase, not master quantity mutation. Product grid Name, Unit, Selling Price, optional category/photo/barcode and relevant stock; hide unwanted columns, quick add/edit and search.

## POS layout and payment

Left: searchable catalogue, optional category/fast-seller tiles, keyboard scanner entry. Right: cart table with product, unit, qty, price, authorized discount, line total and remove. Bottom: large payable, quantity/item count, payment entry. For a smaller desktop window use catalogue/cart tabs and sticky total. On phones, show catalogue/search and a sticky cart summary; tap to open cart/payment, preserving the same prices, quantity and posting contract. Use numeric keyboards for quantities/amounts and validate optional camera barcode scan separately. A simple sale: item selection then one Pay/Save & Print action for exact cash; no unnecessary confirmation. If cash amount entered, show change; not revenue. Payment popup labels:

- CASH (default exact payable), UPI (actual confirmation), उधार (only when enabled).
- Mixed opens Cash/UPI fields and auto computes बाकी. If any remainder, clearly show named customer selection and due.
- Prominent देना/लेना/बाकी as relevant; no tiny hidden amounts. Save disabled states explain missing required field. Save/print loading prevents duplicate posting.
- Success: bill number / paid / due. Printing failure says bill saved, offer reprint; uncertain save says check bill status, do not collect again. Keep original cart/request until resolved.
- Hold/resume only if existing busy-counter acceptance needs it; unpaid draft never posts or reserves stock silently.

## Low-literacy scenarios to observe

Shopkeeper who sells 2 samosas cash; customer gives larger note; UPI; customer asks for udhar; grocery sells 1 bag + 250g; return some goods; collect old due; supplier brings stock; owner counts end-of-day cash. Record how many clicks after item selection, wrong taps, backtracking, labels misunderstood, time, and whether staff can recover without training. Cashier should never need an accounting term to finish a common action. Record actual user observations separately from code audit; do not call a mockup a usability test.

## Print and dates

One fixed A4 and one 80mm layout, merchant/logo/contact/header derived from saved receipt profile, correct line units and total/discount/round-off/payments/due, date dd-MM-yyyy hh:mm AM/PM. Customer receipts omit internal details. Printer selection belongs in Settings on the applicable device; printing from another device must not create a second sale. direct print from existing saved document. Check long names, Hindi glyphs, paper margins/cut, multiple pages, empty results and reprint. PDF template data typed, one calculation engine, no duplicated template arithmetic.

## V2 design audit

Follow [UX audit V2](06-UI-UX-AUDIT.md) for the revised baseline, 50 visual states and 68 operator scenarios. The exact-cash desktop form exposes received/change inline; Mixed is a visible option, credit requires customer; mobile hides global navigation during active checkout. Actual counted cash starts blank. Existing forms and shared components implement these states, not a new route per mockup. Do not expose unapproved hold, automatic allocation or expense policies until reviewed.
