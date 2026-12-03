# R-71 — Subscription billing: manual and gateway collection, GST tax invoice, lapse

Size L. Depends on none (R-09, R-10, R-11 are separate launch blockers). Source: gaps in `docs/runbooks/first-client-launch.md`, each verified against code (see Verified state).

## Goal

The platform bills each tenant for its subscription with a proper GST tax invoice, collects by either mode, and moves unpaid tenants through PAST_DUE to a read-only SUSPENDED state automatically.

## Verified state

`billingService.raise()` creates a `SubscriptionInvoice` with one `amount`; no number, GSTIN, SAC, tax split, PDF or email. Only `recordCharge` (gateway webhook) settles an invoice; `recordFailure` is the only route to PAST_DUE. `GRACE_DAYS = 7` is a constant. `paymentProviderFor("RAZORPAY")` throws `NO_ADAPTER`; `handlePlatformCallback` always parses with the fixture provider and compares an HMAC against env `PLATFORM_GATEWAY_WEBHOOK_SECRET`. `TRIAL_DAYS` sets `trialEndsAt` and nothing reads it. `entitlements` gives `readOnly` for SUSPENDED/CANCELLED and a `pastDue` flag the web never shows. `DocumentSequence` requires a `companyId`, so the platform cannot reuse it directly. The console has plans and a tenant subscription form but no invoice screens; there is no tenant billing page. Existing spec `subscription-billing.spec.ts` covers today's flow.

## Scope

- Platform settings (data, not code): `PlatformBillingSettings` singleton (no tenant): seller legal name, GSTIN, address, state code, SAC and GST rate (entered by the platform admin; no value in code), invoice prefix and financial-year rule, bank and UPI details, default grace days, reminder lead days, gateway selection default. Edited in the console. Seller GSTIN validated with `isValidGstin`. Invoice numbers come from a `PlatformInvoiceSequence` (prefix, fyCode, next) taken with `SELECT ... FOR UPDATE`, same shape as `documentNumberService`, never `count()`.
- Billing intervals and prices (data, not code): `PlanPrice` rows per plan (`interval MONTHLY | HALF_YEARLY | YEARLY | LIFETIME`, `price Decimal`, `isActive`), entered by the platform admin in the console; a plan offers whichever intervals have an active price. `Subscription.billingInterval` picks one; `negotiatedPrice` overrides the price for that interval. The sweep raises the next invoice when `currentPeriodEnd` is reached and advances the period by the interval. A LIFETIME subscription is invoiced once, stays ACTIVE with `currentPeriodEnd` null, and is skipped by the sweep, the trial-expiry job and the past-due job; it can still be suspended or cancelled by a platform admin, with a reason. An optional recurring maintenance charge (`Subscription.maintenancePrice`, `maintenanceInterval`, admin-entered, empty by default) is billed by the sweep without affecting access unless the admin sets it to. `Plan.setupFee Decimal?` (with a per-subscription override) is billed once, as a separate line on the first invoice, flagged `setupFeeBilled` so it never repeats. Remove `priceInrMonthly` values from `PLAN_TIERS` in `packages/shared/src/features.ts` (prices ship as null; migrate the existing column into a MONTHLY `PlanPrice`).
- Collection mode per subscription (`Subscription.collectionMode MANUAL | GATEWAY`, default `MANUAL`), set by a platform admin; `graceDaysOverride Int?` per subscription, `Plan.graceDays Int?` per plan, falling back to the platform setting.
- Tax invoice: `SubscriptionInvoice` gains `invoiceNo`, seller and buyer snapshots (name, GSTIN, address, state code), `taxableValue`, `cgst/sgst/igst`, `total`, `amountPaid`, `sacCode`, `pdfKey?`. Split follows `gst.calc.ts` conventions: seller state code against the tenant's place-of-supply state; intra-state CGST+SGST, otherwise IGST; tenant without GSTIN is B2C. `amount` becomes the taxable value of the plan or negotiated price. Number is assigned at issue and immutable; correction is a credit note path (void plus re-issue), never delete. E-invoice stays out unless the seller crosses the threshold (later via the existing `EInvoiceProvider`).
- PDF via the existing PDF helpers (as `msme-claims.pdf.ts`); email to the owner through `utils/mailer.ts`, with a retry-safe job; `emailedAt` recorded.
- Manual payments (mode a): `SubscriptionPayment` (`invoiceId`, `amount`, `paidOn`, `method UPI | BANK | CHEQUE | CASH | OTHER`, `reference`, `tdsDeducted`, `recordedBy`); partial payments allowed; invoice becomes `PARTIALLY_PAID` then `PAID` when payments plus TDS cover the total; payments never deleted, reversed by a negative-flag row with reason. A receipt PDF can be issued.
- Gateway (mode b): a real `RazorpayProvider` behind `PaymentProvider` (a platform-scope subset: create payment link or order, fetch, verify, parse webhook). Keys come from env (`PLATFORM_RAZORPAY_KEY_ID/SECRET`) or the encrypted settings row (`encryptText`, never returned); signature verified with the raw body and constant-time compare; `paymentProviderFor("RAZORPAY")` returns it and `handlePlatformCallback` picks the provider by configured name instead of always FIXTURE. Autopay mandate is optional (`providerSubscriptionId` path already exists). Webhook idempotency stays on `providerPaymentId` and `PaymentWebhookEvent`.
- Lapse job (pg-boss, daily, one job per tenant under `runAsTenant`, idempotent): trial past `trialEndsAt` with no paid invoice moves to PAST_DUE (or ACTIVE if a payment exists); invoice unpaid past `dueAt` moves ACTIVE to PAST_DUE; PAST_DUE after grace days moves to SUSPENDED; payment of all open invoices restores ACTIVE. Owner gets email warnings at configured lead days. Never touches CANCELLED.
- Tenant billing page (`/billing`, owner permission `billing.view`): plan, status, invoices, PDF download; "Pay now" only when `collectionMode = GATEWAY`; otherwise the platform's bank and UPI details and the invoice reference. A PAST_DUE banner reads `entitlements.pastDue` and shows the days left before suspension.
- Console: invoices list per tenant and global, raise or issue, record payment, void, collection mode and grace on the tenant subscription form, platform billing settings screen.

## Settings and defaults

| Setting                                      | Type                                  | Default                           | Where edited                      |
| -------------------------------------------- | ------------------------------------- | --------------------------------- | --------------------------------- |
| Seller identity, SAC, rate, prefix, bank/UPI | platform settings                     | empty (issuing blocked until set) | Console > Billing settings        |
| Collection mode                              | per subscription                      | `MANUAL`                          | Console tenant subscription form  |
| Grace days                                   | platform, plan, subscription override | empty (admin enters)              | Console (settings, plans, tenant) |
| Trial days                                   | setting (replaces `TRIAL_DAYS`)       | empty (no trial until set)        | Console (move to setting)         |
| Warning lead days                            | list                                  | empty (admin enters)              |
| Plan prices per interval, setup fee          | `PlanPrice`, `Plan.setupFee`          | empty (admin enters)              | Console > Plans                   | Console settings |
| Gateway keys                                 | env or encrypted                      | none                              | Env, console settings             |

## Out of scope

Proration and upgrade credits on a mid-period interval or plan change (follow-up), e-invoice, multi-currency, dunning beyond the warning emails.

## Data model and API

New: `PlatformBillingSettings`, `PlatformInvoiceSequence`, `SubscriptionPayment`; changed: `SubscriptionInvoice`, `Subscription`, `Plan`, `SubscriptionInvoiceStatus` (+`PARTIALLY_PAID`). New migration. `/api/platform/billing/*` stays `requireSuperAdmin`; tenant routes `/api/billing/invoices` and `/api/billing/pay` use `authMiddleware`, `requirePermission` and are tenant-scoped. `GET /api/billing/...` stays readable when SUSPENDED. Webhook at the existing platform callback route.

## Tests

Happy: issue numbers sequentially with the right CGST/SGST vs IGST and B2C case; PDF produced and emailed; manual partial then full payment settles; gateway charge settles; lapse job moves trial, due, past-due, suspended and back on payment; banner shows. Rejections: issuing without seller settings, invalid GSTIN, payment above balance or zero, future-dated payment, unknown invoice, mode GATEWAY without keys, tenant admin calling a platform route, bad or missing webhook signature (401, nothing changes). Idempotency: duplicate webhook, double-run job and double-issue yield one invoice number, one payment, one email. Cross-tenant: tenant A cannot list, download or pay B's invoice; job for A never touches B.
