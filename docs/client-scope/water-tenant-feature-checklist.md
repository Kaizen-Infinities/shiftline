# Tenant feature checklist: core, sales, purchase, inventory, accounts, gst-compliance

## Scope note

This checklist covers one tenant on a plan with the feature keys `core`, `sales`, `purchase`, `inventory`, `accounts` and `gst-compliance` (registry: `packages/shared/src/features.ts`). The optional add-ons `field-app`, `production`, `payroll`, `insights`, `api-access` and `exports` are listed separately and are not part of the base plan. The tenant has several named users, each given a role and permission set by the tenant owner (`/users`, `/roles`, `/role-permissions`). Every business value is tenant-entered: item rates, GST rates and HSN codes, discounts, credit limits and days, stock levels, numbering formats, store names, and any timings. Nothing in the product ships with a price, a tax rate or a schedule for this tenant. Rows were derived from `apps/web/src/navigation/nav.config.ts`, `apps/web/src/routes/AppRoutes.tsx`, `apps/api/src/modules/*/*.routes.ts`, `docs/AS-BUILT.md` (what was seen live on 2026-10-04), `docs/STATUS.md` (2026-10-05), `docs/ROADMAP.md`, `docs/specs/R-66..R-71` and `docs/research/pdw-feature-map.md`. As-built was a read-only walk; "LIVE" means the screen exists on the hosted version, not that every action was exercised.

Status key: **LIVE** = on the hosted version (`a8c7fca2`). **IN MAIN NOT DEPLOYED** = merged to main, not yet on hosted (PR #37, #38 and the fix branches in `docs/STATUS.md`). **PARTIAL** = the screen and API work but an external service is not connected, with the reason given. **PLANNED** = not built.

Requirement tags: INV Inventory, PUR Purchase, SAL Sales, CUS Customer, REM Reminder services, GST Invoicing with and without GST, DIS Discounting, BASE comes with the plan. Each feature appears once, in the section of its main requirement, and carries every tag it serves.

## Requirement coverage summary

Counts are checklist rows in each section below (LIVE + PARTIAL + IN MAIN NOT DEPLOYED; PLANNED pointer rows excluded). BASE also shows how many of those are not fully live.

| Requirement                        | Live features (rows)                    | Planned packages                        | Gaps remaining after planned packages                                                                                                                                               |
| ---------------------------------- | --------------------------------------- | --------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| INV Inventory                      | 21 (19 LIVE, 2 PARTIAL)                 | R-66 (containers), R-70 (starter items) | Batch, expiry and shelf-life tracking (R-69 not in this scope); no web screen for bill of materials or stock transaction lists                                                      |
| PUR Purchase                       | 15 (14 LIVE, 1 PARTIAL)                 | none needed                             | None found for the stated requirement; supplier advances (R-28) and sending POs depend on SMTP or WhatsApp being configured                                                         |
| SAL Sales                          | 19 (14 LIVE, 3 PARTIAL, 2 not deployed) | R-24, R-61                              | Standing orders, recurring invoices and delivery routes (R-72, R-73 not in scope); UPI QR on invoice (R-23); sending depends on SMTP or WhatsApp                                    |
| CUS Customer                       | 12 (10 LIVE, 2 PARTIAL)                 | R-24, R-66, R-67, R-68                  | No promise-to-pay log or escalation (R-25); credit limit is not enforced at invoice until R-24                                                                                      |
| REM Reminder services              | 8 (4 LIVE, 4 PARTIAL)                   | R-68                                    | Automatic reminders need an SMS (DLT), WhatsApp or email channel connected, none is today; no promise-to-pay (R-25); no refill-cycle reminders without standing orders (R-73)       |
| GST Invoicing with and without GST | 20 (15 LIVE, 5 PARTIAL)                 | R-77, R-61                              | E-invoice and e-way bill stay on the fixture provider until a GSP is connected (R-10, an operations task); returns are prepared in app, filed manually; threshold prompt needs R-16 |
| DIS Discounting                    | 6 (5 LIVE, 1 PARTIAL)                   | R-67                                    | None for line, invoice and order discounts; scheme budgets, loyalty and retroactive repricing are out of R-67                                                                       |
| BASE Plan basics                   | 27 (23 LIVE, 2 PARTIAL, 2 not deployed) | R-70, R-71                              | Tenant-side subscription billing does not exist until R-71; hosted version needs the deploy (R-11); messaging not configured                                                        |

Hosted-environment conditions that affect several rows (not feature gaps): e-invoice and e-way bill run on the fixture provider (no GSP connected); WhatsApp Business is not set up; SMTP is not configured so mail is only logged; no payment gateway is connected; the hosted version is two PRs behind main.

## INV: Inventory

- [ ] **Raw material master** — add, edit, list and delete raw materials with unit, category, reorder level and supplier link; next code suggested · LIVE · `/raw-materials`, `/raw-materials/create` · Serves: INV, PUR
- [ ] **Finished goods / sales item master** — add, edit and delete sellable items with rate, HSN, GST rate, grade rates, minimum stock · LIVE · `/sales-products`, `/sales-products/create` · Serves: INV, SAL, GST, DIS
- [ ] **Production product master** — maintain made-in-house products (needed for stock, BOM links) · LIVE · `/products`, `/products/create` · Serves: INV
- [ ] **Categories** — create and manage item categories · LIVE · `/categories` · Serves: INV
- [ ] **Units of measure** — view the unit list used on items and documents · LIVE · `/uoms` · Serves: INV
- [ ] **Storage stores** — create stores (godown, shop, plant) with next-id, edit, deactivate · LIVE · `/storage-stores` · Serves: INV
- [ ] **Wastage stores** — separate stores for scrap and rejects · LIVE · `/wastage-store` · Serves: INV
- [ ] **Bill of materials** — API to define what an item is made from; no standalone screen was found in the web routes, so check before relying on it · PARTIAL (API only, no web screen found) · API `/api/bill-of-materials` · Serves: INV
- [ ] **Raw material stock** — see on-hand quantity per material per store, correct a stock row · LIVE · `/stock` · Serves: INV
- [ ] **Finished goods stock** — see stock per item per store, add opening or manual stock, edit, with critical-level flag against minimum · LIVE · `/finished-stock`, `/finished-stock/create` · Serves: INV
- [ ] **Wastage stock** — record and track scrap and rejects held for disposal or reuse · LIVE · `/wastage-stock`, `/wastage-stock/create` · Serves: INV
- [ ] **Stock transactions ledger** — every in and out is recorded per raw material and finished good (create, edit, delete via API); no dedicated web list found · PARTIAL (API only, no web screen found) · API `/api/raw-material-transactions`, `/api/finished-goods-transactions` · Serves: INV
- [ ] **Stock adjustment** — create a correction after a physical count with a reason, approve it, edit, delete; next number suggested · LIVE · `/inventory/stock-adjustments`, `/inventory/stock-adjustments/create` · Serves: INV
- [ ] **Day-end stock snapshot** — view closing stock by date, category (raw or finished), store and search; run the snapshot now (needs the `eod-stock.run` key) · LIVE (run-now permission key IN MAIN NOT DEPLOYED, on the security-fix branch) · `/inventory/eod-stock` · Serves: INV
- [ ] **Inventory report** — pick snapshot date, category, store and search text, run, choose columns, export to CSV · LIVE · `/reports/inventory` · Serves: INV, BASE
- [ ] **Low-stock alerts on dashboard** — finished-goods items below minimum shown as critical · LIVE · `/dashboard` · Serves: INV
- [ ] **Stock valuation and closing stock** — monthly valuation ledger, closing stock, post stock movement, backfill valuation · LIVE · `/accounts/costing` · Serves: INV, BASE
- [ ] **Stock in and out through documents** — goods receipt raises stock, sales invoice and dispatch reduce it, returns reverse it; cancelling reverses the stock effect (see PUR, SAL) · LIVE · `/invoice`, `/sales-invoices`, `/production/goods-dispatch` · Serves: INV, PUR, SAL
- [ ] **Opening stock import** — upload opening stock from a spreadsheet; file checked first, nothing written until clean · LIVE · `/settings/imports` · Serves: INV, BASE
- [ ] **Job-work challans** — send material to a job worker, receive it back, cancel, print challan, register and ITC-04 · LIVE · `/production/job-work` · Serves: INV, GST
- [ ] **Imports (bill of entry) and landed cost** — record bills of entry and see landed cost per line · LIVE · API `/api/currency/bills-of-entry` · Serves: INV, PUR, GST

## PUR: Purchase

- [ ] **Supplier master** — add, edit, delete suppliers with GSTIN, MSME class, terms; next code suggested; import from spreadsheet · LIVE · `/suppliers`, `/suppliers/create` · Serves: PUR
- [ ] **Supplier price list** — record current and revised rate per supplier and material, see history, remove a row · LIVE · `/suppliers/:supplierId/material-prices` · Serves: PUR
- [ ] **Purchase order** — create, edit, view, delete; next code suggested; discount per order (percent or flat) · LIVE · `/purchase-orders`, `/purchase-orders/create` · Serves: PUR, DIS
- [ ] **Send purchase order** — email or WhatsApp the PO to the supplier · PARTIAL (SMTP not configured, mail only logged; WhatsApp not set up) · `/purchase-orders/view/:id` · Serves: PUR
- [ ] **Goods receipt (GRN) and supplier bill** — receive goods against a PO or directly, record supplier invoice with discount, GST and store, edit, delete, cancel (stock and books reversed) · LIVE · `/invoice`, `/invoice/create` · Serves: PUR, GST, DIS
- [ ] **View and print GRN** — open the receipt and print it · LIVE · `/invoice/details/:id` · Serves: PUR
- [ ] **Purchase return** — return goods to a supplier, raised as a debit note; edit, cancel · LIVE · `/purchase-returns` · Serves: PUR, GST
- [ ] **Expenses** — record an expense, submit for approval, approve or reject, edit, cancel · LIVE · `/expenses` · Serves: PUR, BASE
- [ ] **Purchase report** — filter by supplier, status, date range, export CSV · LIVE · `/reports/purchase` · Serves: PUR, BASE
- [ ] **Supplier payables and ageing** — outstanding per supplier, ageing buckets, per-supplier breakdown · LIVE · `/accounts/payable`, `/accounts/payable/:supplierId` · Serves: PUR, BASE
- [ ] **Pay a supplier** — payment voucher against a bill or on account · LIVE · `/accounts/payment-voucher/add` · Serves: PUR, BASE
- [ ] **MSME payment-due tracking** — 15 and 45 day clock for micro and small suppliers, payment warning, 43B(h) disallowance, Form 1 prepared for approval · LIVE · `/payable/msme` · Serves: PUR, GST
- [ ] **TDS on supplier payments** — preview and record deduction, challan, quarterly returns, Form 16A · LIVE (portal filing not automated) · `/compliance/tds` · Serves: PUR, GST
- [ ] **Reverse charge purchases** — flag a supplier bill as reverse charge; posts to the RCM ledgers · LIVE · `/invoice/create` · Serves: PUR, GST
- [ ] **ITC and supplier invoice matching** — input credit register, GSTR-2B import and IMS accept or reject · LIVE · `/compliance/gst` · Serves: PUR, GST

## SAL: Sales

- [ ] **Quotation** — create and edit a price offer, send for approval, convert to a sales order, download PDF · LIVE · `/quatation-order`, `/quatation-order/create` · Serves: SAL, DIS
- [ ] **Send quotation** — email or WhatsApp the quotation · PARTIAL (SMTP not configured, mail only logged; WhatsApp not set up) · `/quatation-order` · Serves: SAL
- [ ] **Sales order** — create, edit, confirm, view status, delete; drafts and approvals; order-level discount; credit-block check on save · LIVE · `/sales-order`, `/sales-order/create` · Serves: SAL, CUS, DIS
- [ ] **Sales invoice** — create with items, per-line rate, discount and tax, store, due date, notes, optional on-the-spot receipt; edit, view, delete · LIVE · `/sales-invoices`, `/sales-invoices/create` · Serves: SAL, GST, DIS
- [ ] **Cancel sales invoice** — cancel with reversal in books and stock; refused while a live IRN or e-way bill exists · LIVE · `/sales-invoices/details/:id` · Serves: SAL, GST
- [ ] **Print and PDF invoice** — print or download the invoice from the view page · LIVE · `/sales-invoices/details/:id` · Serves: SAL, GST
- [ ] **Send invoice** — email or WhatsApp the invoice to the customer · PARTIAL (SMTP not configured, mail only logged; WhatsApp not set up) · `/sales-invoices/details/:id` · Serves: SAL, CUS
- [ ] **Record receipt against invoice** — cash, bank or cheque receipt, partial allowed, cheque details captured · LIVE · `/sales-invoices/details/:id` · Serves: SAL, CUS
- [ ] **Sales return and credit note** — raise a return against an invoice, credit note raised, edit, cancel · LIVE · `/sales-returns`, `/sales-returns/create` · Serves: SAL, GST
- [ ] **Advances received** — take a customer advance (with GST), adjust against invoices, refund · LIVE · `/sales/advances` · Serves: SAL, CUS, GST
- [ ] **Goods dispatch** — create dispatch note from eligible orders, gate approval, store receipt approval · LIVE · `/production/goods-dispatch` · Serves: SAL, INV
- [ ] **Delivery schedules** — customer call-off schedules, due this week, record dispatch against a line, on-time-in-full adherence · LIVE · `/sales/delivery-schedules` · Serves: SAL, CUS
- [ ] **Advance shipping notice and labels** — build an ASN from invoices, export, print labels with QR · IN MAIN NOT DEPLOYED (PR #37) · `/sales/asn` · Serves: SAL
- [ ] **Customer part numbers** — map each customer's part number and standard pack to your items · IN MAIN NOT DEPLOYED (PR #37) · `/sales/customer-part-numbers` · Serves: SAL, CUS
- [ ] **Foreign-currency and export invoices** — currency and rate on the invoice, LUT or with-tax export, shipping bill fields · LIVE · `/sales-invoices/create` · Serves: SAL, GST
- [ ] **TCS on sales** — collect TCS on eligible sales when the preview is accepted · LIVE · `/sales-invoices/create` · Serves: SAL, GST
- [ ] **Sales report** — filter by date range, order number, customer, status, dispatch type; choose columns; export CSV · LIVE · `/reports/sales` · Serves: SAL, BASE
- [ ] **Dashboard sales tiles** — overview, trend, recent sales, top products · LIVE · `/dashboard` · Serves: SAL, BASE
- [ ] **Order numbering** — next order and quotation codes are suggested; they are built from the last row, not the per-branch series (known defect R-61) · PARTIAL (race and series defect, fixed by R-61) · `/sales-order/create` · Serves: SAL

## CUS: Customer

- [ ] **Customer master** — add, edit, delete customers with firm and display name, GSTIN (validated), mobile and phones, email, multiple addresses, status (Active, On hold, Blocked, Lead, Inactive) · LIVE · `/customers`, `/customers/create` · Serves: CUS, GST
- [ ] **Customer credit terms** — credit limit, credit days, overdue interest rate, opening balance (debit or credit) · LIVE · `/customers/edit/:id` · Serves: CUS, BASE
- [ ] **Credit status and block check** — credit status per customer; sales orders can be blocked when over the limit (not yet enforced at invoice and dispatch, see R-24) · PARTIAL (enforced on order only) · `/sales-order/create` · Serves: CUS, SAL
- [ ] **Customer types** — define customer types to group customers (API CRUD; used on the customer form) · LIVE · `/customers/create` · Serves: CUS
- [ ] **Customer grades** — define grades; the item master carries a rate per grade · LIVE · `/customers/create` · Serves: CUS, DIS
- [ ] **Customer import** — upload customers from a spreadsheet with a pre-check · LIVE · `/settings/imports` · Serves: CUS, BASE
- [ ] **Customer receivables and ageing** — outstanding per customer, ageing buckets, per-customer breakdown · LIVE · `/accounts/receivable`, `/accounts/receivable/:customerId` · Serves: CUS, BASE
- [ ] **Customer ledger statement** — statement per ledger, single or merged · LIVE · `/accounts/ledger-statement` · Serves: CUS, BASE
- [ ] **Receipt voucher** — post a customer receipt on account or against invoices · LIVE · `/accounts/receipt-voucher/add` · Serves: CUS, BASE
- [ ] **Customer addresses and multiple ship-to** — several addresses per customer (label, line, city, state, pincode) used for place of supply · LIVE · `/customers/create` · Serves: CUS, GST
- [ ] **Delivery adherence per customer** — on-time-in-full view per customer schedule · LIVE · `/sales/delivery-schedules` · Serves: CUS, SAL
- [ ] **Customer payment link** — raise a payment link against an invoice and share by SMS · PARTIAL (payment gateway not connected; no links raised) · `/accounts/payment-links` · Serves: CUS, REM

## REM: Reminder services

- [ ] **Send an SMS to a customer** — manual send from approved templates, preview first, message log, daily cap; needs DLT-registered templates · PARTIAL (SMS provider and templates not confirmed live; Sent and Account tabs unseen in as-built) · `/settings/sms` · Serves: REM
- [ ] **WhatsApp document send** — send quotation, invoice or PO by WhatsApp from the document · PARTIAL (WhatsApp Business not set up) · `/whatsapp`, document pages · Serves: REM, SAL
- [ ] **Email document send** — send documents by email from the document page · PARTIAL (SMTP not configured, mail only logged) · `/email-config` · Serves: REM
- [ ] **Overdue and ageing lists to call from** — receivables ageing and per-customer breakdown give the list staff work from by hand · LIVE · `/accounts/receivable` · Serves: REM, CUS
- [ ] **Cheque due list** — post-dated cheques due for presentation · LIVE · `/accounts/bank-reconciliation` · Serves: REM, CUS
- [ ] **In-app notifications** — alerts and read-all inside the app · LIVE · `/notifications` · Serves: REM, BASE
- [ ] **Compliance calendar nudges** — daily job nudging GST, TDS and other filing due dates · LIVE · `/compliance/calendar` · Serves: REM, GST
- [ ] **GSTR-2B follow-up to suppliers** — preview and send a follow-up for missing supplier invoices · PARTIAL (needs a sender configured) · `/compliance/gst` · Serves: REM, PUR
- [ ] **Automatic customer payment and refill reminders** — none exist today; see R-68 in "To be built" · PLANNED · n/a · Serves: REM

## GST: Invoicing with and without GST

- [ ] **GST tax invoice** — tax split from the issuing branch's state against place of supply (CGST+SGST or IGST), HSN and rate defaulted from the item and copied onto the line; per-line rate override · LIVE · `/sales-invoices/create` · Serves: GST, SAL
- [ ] **Bill of supply (no GST)** — invoices without GST for non-registered tenants or nil-rated sales; same invoice flow without tax · LIVE (code path present; not exercised in as-built) · `/sales-invoices/create` · Serves: GST
- [ ] **Mixed taxable and nil-rated lines** — each line carries its own rate and HSN, nil lines reported in GSTR-1 nil/exempt · LIVE · `/sales-invoices/create` · Serves: GST
- [ ] **Place of supply and reverse charge** — choose place of supply, flag reverse charge · LIVE · `/sales-invoices/create` · Serves: GST
- [ ] **Invoice numbering** — one series per document type, branch and financial year; prefix, sequence length and format set by the tenant · LIVE (sales orders and quotations excepted, R-61) · `/settings/invoice` · Serves: GST, BASE
- [ ] **GST and HSN rates master** — maintain GST rates and HSN codes, look up by code, import HSN · LIVE · `/settings/gst` · Serves: GST
- [ ] **GSTIN validation and states** — check a GSTIN, list state codes · LIVE · `/customers/create` · Serves: GST
- [ ] **Credit and debit notes** — raised automatically from sales and purchase returns · LIVE · `/sales-returns`, `/purchase-returns` · Serves: GST
- [ ] **E-invoice (IRN)** — check applicability, generate IRN with QR on a B2B invoice, cancel with reason, register of Pending, Generated, Failed, Cancelled · PARTIAL (fixture provider, no GSP connected, nothing reaches the portal) · `/compliance/e-invoices` · Serves: GST
- [ ] **E-invoice setup** — provider, base URL, client id and secret, API user (secrets encrypted, never shown), verify connection · LIVE · `/settings/e-invoice` · Serves: GST
- [ ] **E-way bill** — generate from an invoice, update Part B, extend, cancel, consolidated bill, expiry tracking, trip sheets · PARTIAL (fixture provider, no GSP) · `/compliance/eway-bills` · Serves: GST
- [ ] **Transporters** — add, edit, delete transporter master used on e-way bills · LIVE · `/settings/transporters` · Serves: GST
- [ ] **GSTR-1** — computed from books for a chosen month and GSTIN, portal JSON download, register for approval, mark filed · PARTIAL (download and internal approval only; no portal filing) · `/compliance/gst` · Serves: GST
- [ ] **GSTR-3B and ITC** — summary from the books, ITC register with edits, register for approval · PARTIAL (no portal filing) · `/compliance/gst` · Serves: GST
- [ ] **GSTR-2B and IMS** — import or pull 2B, reconcile, accept or reject invoices, push · PARTIAL (needs GSP for pull and push; file import works) · `/compliance/gst` · Serves: GST
- [ ] **GSTR-9 annual return and ITC-04** — prepared from the books · LIVE · `/compliance/gst` · Serves: GST
- [ ] **TDS and TCS** — sections and rates, deductions, challans, 26Q, 27Q, 24Q files, Form 16A · LIVE (no portal filing) · `/compliance/tds` · Serves: GST, BASE
- [ ] **Filing approvals (maker-checker)** — a filing prepared by one person must be approved by another; send, approve, reject, mark submitted · LIVE · `/compliance/approvals` · Serves: GST, BASE
- [ ] **Compliance calendar** — due dates for GST and other filings · LIVE · `/compliance/calendar` · Serves: GST
- [ ] **HSN summary in returns** — HSN-wise summary inside GSTR-1 · LIVE · `/compliance/gst` · Serves: GST
- [ ] **Tax status per item and e-way applicability** — see R-77 in "To be built" · PLANNED · n/a · Serves: GST

## DIS: Discounting

- [ ] **Line discount on invoice** — discount amount per line on a sales invoice, taxed on the net · LIVE · `/sales-invoices/create` · Serves: DIS, GST
- [ ] **Invoice-level discount** — percent or flat discount on the whole invoice · LIVE · `/sales-invoices/create` · Serves: DIS
- [ ] **Order and quotation discount** — percent or flat order-level discount from the quotation form · LIVE · `/quatation-order/create`, `/sales-order/create` · Serves: DIS, SAL
- [ ] **Grade-based rates** — item master holds a rate per customer grade, picked up on documents · LIVE · `/sales-products/create` · Serves: DIS, CUS
- [ ] **Free-text price list on customer** — note field only; does not price anything (R-67 replaces it) · PARTIAL (not applied to documents) · `/customers/create` · Serves: DIS, CUS
- [ ] **Purchase discounts** — percent or flat discount on a PO and on a GRN bill · LIVE · `/purchase-orders/create`, `/invoice/create` · Serves: DIS, PUR
- [ ] **Customer-specific rates, price lists, schemes** — see R-67 in "To be built" · PLANNED · n/a · Serves: DIS

## BASE: Comes with the plan

- [ ] **Dashboard** — money tiles, trend, recent sales, top products, tasks, inventory and alert tiles · LIVE · `/dashboard` · Serves: BASE
- [ ] **Onboarding wizard** — owner completes company, GST and places of business, financial year, bank accounts, invite team, review; only completion marks the company onboarded · LIVE (no step for templates or settings yet) · `/onboarding` · Serves: BASE
- [ ] **Company settings** — name, address, GSTIN, logo, branding · LIVE · `/settings/company` · Serves: BASE
- [ ] **Invoice settings** — prefix, sequence length, format, financial year, print layout and terms · LIVE · `/settings/invoice` · Serves: BASE, GST
- [ ] **Users and invitations** — invite, resend, revoke, activate and deactivate; joiners accept by link, no password by email · LIVE · `/users` · Serves: BASE
- [ ] **Roles and permissions** — create roles, set which screens and actions each role may use, effective immediately · LIVE · `/roles`, `/role-permissions`, `/permissions` · Serves: BASE
- [ ] **Profile and language** — own profile and locale; Tamil interface exists · LIVE (profile); IN MAIN NOT DEPLOYED (Tamil UI, PR #37) · `/profile` · Serves: BASE
- [ ] **Sign-in and password reset** — login, refresh, reset · LIVE (email reset needs `RESEND_API_KEY`, audit-fix branch not merged) · `/login`, `/reset` · Serves: BASE
- [ ] **Data imports** — customers, suppliers, products, raw materials, opening balances, opening stock, HSN; downloadable template and pre-check · LIVE · `/settings/imports` · Serves: BASE
- [ ] **Account export** — download all company data as JSON lines plus files, kept 24 hours · LIVE · `/settings/export` · Serves: BASE
- [ ] **Chart of accounts** — groups and ledgers, add and edit, opening balance per ledger · LIVE · `/accounts/chart-of-accounts` · Serves: BASE
- [ ] **Vouchers** — journal, payment, receipt, contra; add, list, cancel (reversal, never delete) · LIVE · `/accounts/journal-entry`, `/accounts/payment-voucher`, `/accounts/receipt-voucher`, `/accounts/contra-entry` · Serves: BASE
- [ ] **Books** — day book, cash book, bank book, ledger statement and merged ledger · LIVE · `/accounts/day-book`, `/accounts/cash-book`, `/accounts/bank-book` · Serves: BASE
- [ ] **Financial statements** — profit and loss (many layouts including Schedule III, by period), balance sheet, trial balance, cash flow · LIVE · `/accounts/profit-loss`, `/accounts/balance-sheet`, `/accounts/trial-balance`, `/accounts/cash-flow` · Serves: BASE
- [ ] **Bank and cash** — bank accounts, statement import, auto-match and manual match, reconciliation, cheques and post-dated cheques, petty cash · LIVE · `/accounts/bank-accounts`, `/accounts/bank-reconciliation`, `/accounts/petty-cash` · Serves: BASE
- [ ] **Payment links and gateway** — links and gateway tabs, simulate, refresh, cancel · PARTIAL (payment gateway not connected) · `/accounts/payment-links` · Serves: BASE, CUS
- [ ] **Period control and year-end** — lock periods, reopen, prepare closing journal, second person approves, reverse or discard · LIVE · `/accounts/year-end` · Serves: BASE
- [ ] **Audit trail** — filter by entity, action, user, date, request id; export; recorded by the database, not editable · LIVE · `/reports/audit` · Serves: BASE
- [ ] **Tally export** — XML of masters and vouchers for the accountant, name mapping, confirm or discard a run · LIVE · `/accounts/tally` · Serves: BASE
- [ ] **Fixed assets** — classes, register, depreciation run, disposal, opening import · LIVE (screen was still loading when walked, content unverified) · `/accounts/fixed-assets` · Serves: BASE
- [ ] **Costing, budgets, cost centres** — cost centres, budgets and variance, cost sheets, P&L by cost centre · LIVE (job costing IN MAIN NOT DEPLOYED, PR #37) · `/accounts/costing` · Serves: BASE
- [ ] **MSME delayed-payment claims** — eligible bills, claim, status, PDF · IN MAIN NOT DEPLOYED (PR #37) · `/accounts/msme-claims` · Serves: BASE, PUR
- [ ] **Subsidy tracker** — schemes, entitlement, claims, reminders, CSV export · IN MAIN NOT DEPLOYED (PR #38) · `/accounts/subsidies` · Serves: BASE
- [ ] **Messaging settings** — WhatsApp, email, SMS and OTP settings · PARTIAL (not configured on hosted) · `/whatsapp`, `/email-config`, `/settings/sms` · Serves: BASE
- [ ] **Data retention** — view and edit retention policy per data class, run a sweep · LIVE (no screen listed in the hub, API present) · API `/api/retention` · Serves: BASE
- [ ] **Departments and shifts** — department and shift masters (also in core) · LIVE · `/departments`, `/shifts` · Serves: BASE
- [ ] **Subscription and plan** — tenant sees plan, status, invoices and pays; none of this exists on the tenant side today (platform console shows plans) · PLANNED (R-71) · n/a · Serves: BASE
- [ ] **Entitlement gating** — nav and API hide screens the plan does not include · LIVE · all screens · Serves: BASE

## Optional add-ons (not on this plan)

- field-app: sales executives' mobile app with visits, orders, collections and a live map; no agent positions on the live tenant.
- production: machines, production orders, weekly and daily planning, shift console, hourly output, wastage, OEE, TV board, order T&A, process routes.
- payroll: employees' attendance, payroll runs, statutory dues (PF, ESI, PT, LWF, TDS), salary advances, registers, fines, leave.
- insights: read-only aggregations for TV walls and external dashboards.
- api-access: integration tokens for third-party systems.
- exports: export incentives (RoDTEP, RoSCTL, drawback), EPCG and Advance Authorisation obligations, forex.
- Also in the registry and not on this plan: shop-floor (machine telemetry, andon, energy, maintenance).

## To be built for this tenant

All rows are PLANNED and are not in the product today.

### R-24: Credit limit enforced at invoice and dispatch (docs/ROADMAP.md)

- [ ] **Block or warn at invoice** — over-limit customers stopped when raising a sales invoice (today only sales order and customer form check) · PLANNED · Serves: CUS, SAL
- [ ] **Block or warn at dispatch** — same check on a goods dispatch · PLANNED · Serves: CUS, SAL

### R-61: Numbering from the document series (docs/ROADMAP.md)

- [ ] **Sales order and quotation numbers** — one per-branch, per-financial-year series, no duplicate under concurrent saves · PLANNED · Serves: SAL, GST

### R-66: Returnable containers (docs/specs/R-66-returnable-containers.md)

- [ ] **Returnable flag and container link** — mark any item returnable; a sellable item points at its container item so a sale issues the containers · PLANNED · Serves: INV, CUS
- [ ] **Container ledger per customer** — issued, returned, written-off and adjusted counts, balance still out, append-only · PLANNED · Serves: INV, CUS
- [ ] **Record return dialog** — book returned containers against a customer, reject above held · PLANNED · Serves: INV, CUS
- [ ] **Optional deposit** — deposit per unit on the item, override by customer type or customer; collected on the invoice or as a separate receipt, refunded or forfeited · PLANNED · Serves: CUS, GST
- [ ] **Write-off after N days** — tenant-set days; unreturned containers raised as a normal numbered invoice using the item's HSN and rate, suggest or auto-draft · PLANNED · Serves: INV, GST
- [ ] **Containers tab and balances report** — on the customer, with a company-wide balances report · PLANNED · Serves: CUS, INV
- [ ] **Containers settings** — enable, deposits, mode, write-off days, all tenant-entered · PLANNED · Serves: BASE

### R-67: Customer pricing and quantity schemes (docs/specs/R-67-customer-pricing-and-schemes.md)

- [ ] **Price lists** — dated rate per item with optional minimum quantity, assigned to a customer or customer type · PLANNED · Serves: DIS, CUS
- [ ] **Rate resolution on documents** — customer rate, customer list, type list, grade rate, item rate; source shown, line still overridable · PLANNED · Serves: DIS, SAL
- [ ] **Buy X get Y scheme** — free quantity as a zero-priced line that moves stock, same or other item · PLANNED · Serves: DIS
- [ ] **Slab discount scheme** — quantity bands giving a discount before tax · PLANNED · Serves: DIS, GST
- [ ] **Scheme controls** — validity, customer-type scope, stacking, priority, display per line or total, override permission with reason · PLANNED · Serves: DIS
- [ ] **Pricing settings and customer form select** — replaces the free-text price list on the customer · PLANNED · Serves: DIS, CUS

### R-68: Customer reminders (docs/specs/R-68-customer-reminders.md)

- [ ] **Reminder types** — payment due, payment overdue (tenant-entered thresholds and repeat), refill due, service due, container out; each enabled only after timings are entered · PLANNED · Serves: REM
- [ ] **Channel priority and fallback** — SMS, WhatsApp, email in the order the tenant sets, skipping unconnected ones · PLANNED · Serves: REM
- [ ] **Templates** — per type and channel with whitelisted variables, edited in settings · PLANNED · Serves: REM
- [ ] **In-app call list** — when no channel is connected, due reminders listed with Mark called and Dismiss with note · PLANNED · Serves: REM, CUS
- [ ] **Per-customer opt-out and frequency** — opt-out, per-channel flags, minimum days between reminders · PLANNED · Serves: REM, CUS
- [ ] **Quiet hours and reminder log** — messages deferred, not dropped; one log row per reminder · PLANNED · Serves: REM

### R-70: Industry templates in onboarding (docs/specs/R-70-industry-templates.md)

- [ ] **Template step in the wizard** — pick a starter template (or start empty), preview, tick sections, edit rows, apply · PLANNED · Serves: BASE
- [ ] **Starter data** — units, items with returnable links, BOM shapes, reminder wording; no prices or rates · PLANNED · Serves: INV, BASE
- [ ] **How you sell step** — containers and deposits, price lists and schemes, reminders and channels, set by the owner · PLANNED · Serves: BASE
- [ ] **Idempotent re-apply** — applying twice changes nothing and keeps edits; console can re-apply · PLANNED · Serves: BASE

### R-71: Subscription billing (docs/specs/R-71-subscription-billing.md)

- [ ] **Billing page** — plan, status, invoices, PDF download, past-due banner with days left · PLANNED · Serves: BASE
- [ ] **GST tax invoice for the subscription** — numbered, with PDF and email to the owner · PLANNED · Serves: BASE, GST
- [ ] **Manual payment or gateway** — bank and UPI details with reference, or Pay now when gateway collection is on · PLANNED · Serves: BASE
- [ ] **Automatic lapse** — trial expiry and unpaid invoices move to past due, then read-only suspended after grace days; restored on payment · PLANNED · Serves: BASE

### R-77: Tax status per item and e-way applicability (docs/research/pdw-feature-map.md)

- [ ] **Exempt flag per item** — mark an item exempt or nil-rated · PLANNED · Serves: GST, INV
- [ ] **E-way threshold setting** — tenant-entered value · PLANNED · Serves: GST
- [ ] **Warning before generating an e-way bill** — applicability by line mix, never a silent skip · PLANNED · Serves: GST

## Not included / known limitations

- Batch number, manufacture and expiry dates, shelf life and first-expiry-first-out on finished goods are not in the base product (R-69 is specified, not in this scope; only a production order batch number exists).
- No customer standing orders, subscriptions, recurring invoices, delivery routes, trips or van run sheets (R-72, R-73 are research items, not in this scope). Delivery schedules today are customer call-off schedules, not a delivery round.
- No collector cash and empties day-end settlement, no prepaid wallet or coupon books.
- No promise-to-pay log or automatic dunning (R-25); no UPI QR on the invoice print (R-23).
- No bulk or tanker rate cards or trip-based consolidated invoices (R-76).
- No quality, lab test, compliance-licence or process-log screens; no calibration or consumables planner.
- No AMC or rental-asset contracts, no dealer territory or targets.
- No screens were found for bill of materials, raw material and finished goods transaction lists, store types, locations, colours, sizes, sub-categories or product images although API modules exist; confirm with the permission matrix before promising them.
- E-invoice, e-way bill and GST portal filing do not reach the portal until a GSP is connected (fixture provider only). GST returns are prepared and approved in app; filing on the portal is manual.
- WhatsApp, SMTP and SMS sending and the payment gateway are not configured on the hosted version.
- Hosted version is behind main: items marked IN MAIN NOT DEPLOYED need the deploy (R-11).
- Not seen in as-built: printouts and PDFs from the server side, realtime updates, other roles, plan limits, invitation flow. Rows marked LIVE for these were derived from code, not observed.
- No hosted-environment backups off the host; one node, no high availability (see `docs/AS-BUILT.md`).
