# First paying client: launch checklist

Audit of `main` (1ce2595, PR #47) on 2026-12-03 for onboarding the first paying tenant, a packaged
drinking water plant, on a monthly subscription. Read from code and docs; nothing was run live.
Status is done / partial / missing. Size is S (under a day), M (days), L (a week or more).
Hosting facts are in [`hosting.md`](hosting.md); backups in [`backup-restore.md`](backup-restore.md).

## Blockers before go-live

| Item                                                                                                                                                                                                                                                                                                             | Status  | Evidence                                                                               | Size |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- | -------------------------------------------------------------------------------------- | ---- |
| Deploy `main`; live is `a8c7fca2`, `main` is far ahead (PR #37, #38, security, QA and audit fixes, migrations)                                                                                                                                                                                                   | missing | `docs/STATUS.md`, R-11; run `shiftline status`                                         | S    |
| Run the F01-F10 reconciliation queries before that deploy (two tenant-role migrations)                                                                                                                                                                                                                           | missing | `docs/handoff/2026-10-04-security-fixes.md`                                            | S    |
| Close plain-HTTP port 8090, then `COOKIE_SECURE=true`, fix `X-Forwarded-Proto`                                                                                                                                                                                                                                   | missing | `hosting.md` Known gaps, R-09                                                          | S    |
| Email actually sends. Invitations, user welcome, statements and invoices go through SMTP (`utils/mailer.ts`); only password reset uses Resend (`utils/resend.ts`). Setting `RESEND_*` alone does NOT make owner invitations send. Either set `SMTP_*` / `EmailConfig`, or move `invitation.service.ts` to Resend | missing | `modules/users/invitation.service.ts:91`, `auth.service.ts:628`, `config/env.ts:75-88` | S    |
| `RESEND_API_KEY` and `RESEND_FROM` on the hosted stack (password reset)                                                                                                                                                                                                                                          | missing | `handoff/2026-10-17-main-audit-fixes.md`                                               | S    |
| Off-host backups. Dumps (daily 01:30 IST, 30 days) share the disk with Postgres; the upload step was never built                                                                                                                                                                                                 | missing | `jobs/backup.job.ts`, `backup-restore.md` Off-site copies, R-10                        | M    |
| Restore drill from an off-host copy, timings recorded                                                                                                                                                                                                                                                            | missing | `backup-restore.md` (last drill 2026-09-06, local only)                                | S    |
| Offline copy of `DATA_ENCRYPTION_KEY` (GSP, SMTP secrets unreadable without it)                                                                                                                                                                                                                                  | missing | `hosting.md`, R-10                                                                     | S    |
| Monitoring and alerts. Only k8s probes; `SENTRY_DSN` is supported but unset; no uptime check, no alert when the worker or a job dies                                                                                                                                                                             | partial | `lib/sentry.ts`, `routes/health.routes.ts`, `lib/jobs.ts`                              | M    |
| Single node, one replica, no HA: agree downtime expectations with the client                                                                                                                                                                                                                                     | partial | `hosting.md` Known gaps                                                                | S    |
| Decisions open from audit: `GET /api/companies/public` picks an arbitrary tenant (matters once there are two tenants), invoice-edit clears payments, `DATA_ENCRYPTION_KEY` fallback                                                                                                                              | partial | `handoff/2026-10-17-main-audit-fixes.md`                                               | M    |
| Set `DATA_ENCRYPTION_KEY` and `JWT_*` explicitly in production (env validated, but check the live values)                                                                                                                                                                                                        | unknown | `config/env.ts:43,123`                                                                 | S    |

## Subscription billing gaps

What exists: plans with price, seats and features (`Plan`), one `Subscription` per tenant with status
TRIALING/ACTIVE/PAST_DUE/SUSPENDED/CANCELLED and a negotiated monthly price, a `SubscriptionInvoice` row
per month, a monthly sweep on the 1st at 03:30 IST, and a gateway webhook that settles invoices.
Platform console has plans and tenant detail with a subscription form
(`apps/web/src/modules/platform/pages/PlansPage.tsx`, `TenantDetailPage.tsx`).
Default catalogue: Starter 2,999, Growth 7,999 per month, Enterprise on request (`packages/shared/src/features.ts`).

| Item                                                                                                                                                                                                                                                                                                                     | Status  | Evidence                                                                                               | Size |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------- | ------------------------------------------------------------------------------------------------------ | ---- |
| Proper GST tax invoice from the platform company to the tenant. `SubscriptionInvoice` is only a ledger row: no invoice number, no SAC (998313/998314), no GSTIN of either side, no CGST/SGST/IGST split, no 18% GST (amount is a single figure), no PDF, no e-invoice, no email                                          | missing | `schema.prisma` `SubscriptionInvoice` (line ~6054), `payments/billing.service.ts` `raise()`            | L    |
| Our own seller identity: no platform-company GSTIN, address, bank details or invoice series in config or schema; the platform has no tenant, so the tenant document engine (`documentNumberService`) cannot be reused as is                                                                                              | missing | `config/env.ts`, `modules/documents`                                                                   | M    |
| Invoice delivery: nothing emails the invoice or a payment reminder to the tenant owner                                                                                                                                                                                                                                   | missing | `billing.service.ts` (no mail call), `jobs/billing.job.ts`                                             | M    |
| Payment recording. Only the gateway webhook (`recordCharge`) moves an invoice to PAID. There is no "mark paid" for a bank transfer or UPI/NEFT cheque, no receipt, no TDS-deducted-by-client handling                                                                                                                    | missing | `payments/billing.service.ts`, `payments.routes.ts:195-240`                                            | M    |
| Gateway: Razorpay is a stub that throws `NO_ADAPTER`; only a fixture provider exists. `PLATFORM_GATEWAY_WEBHOOK_SECRET` is the only wiring. Start with manual mark-paid and offline UPI; build Razorpay later                                                                                                            | missing | `payments/providers/index.ts`, `webhook.service.ts:98`                                                 | L    |
| Trial to active: tenants start TRIALING for 14 days (`TRIAL_DAYS`) but nothing ever acts on `trialEndsAt`; no job flips an expired trial or warns the owner. A tenant stays in the trial indefinitely                                                                                                                    | missing | `provisioning.service.ts:368-377`, no reader of `trialEndsAt` outside display                          | M    |
| Past due to suspended: `recordFailure` sets PAST_DUE only from a gateway failure; nothing moves an unpaid DUE invoice past `dueAt` (7 days, `GRACE_DAYS`) to PAST_DUE or SUSPENDED. Unpaid and unnoticed invoices never lock anyone                                                                                      | missing | `billing.service.ts` (`GRACE_DAYS`, `recordFailure`)                                                   | M    |
| Lapse behaviour once SUSPENDED/CANCELLED is set by hand: tenant goes read-only (writes return 403 `SUBSCRIPTION_INACTIVE`, view and export still work). PAST_DUE only sets a `pastDue` flag; the web app does not read it, so there is no banner. Platform deactivation (`Company.isActive=false`) blocks login entirely | partial | `middleware/feature.middleware.ts:33`, `entitlements/entitlement.service.ts:98`, `auth.service.ts:166` | S    |
| Grace period is a constant (7 days, not per plan or tenant) and not shown to the tenant                                                                                                                                                                                                                                  | partial | `billing.service.ts`                                                                                   | S    |
| Sweep bills the 1st of the month for the whole month. No proration for a mid-month start, no billing in advance for the first month, no annual option, no upgrade/downgrade credit                                                                                                                                       | partial | `billing.service.ts` `sweepAllTenants`                                                                 | M    |
| Tenant-facing billing page: tenant owner cannot see plan, invoices or pay                                                                                                                                                                                                                                                | missing | `apps/web/src/modules/upgrade/pages/UpgradePage.tsx` (plan info only)                                  | M    |
| Console has no invoices list or raise-invoice screen (API only: `GET/POST /api/platform/billing`)                                                                                                                                                                                                                        | partial | `payments.routes.ts:196`, `TenantDetailPage.tsx`                                                       | M    |
| Test coverage of the above                                                                                                                                                                                                                                                                                               | done    | `apps/api/test/integration/subscription-billing.spec.ts`                                               | -    |

Smallest viable path for client one: raise invoices outside Shiftline (Zoho Books or the existing books of
the platform company) while the above is built, and set the tenant's subscription to ACTIVE by hand
with a `negotiatedMonthlyPrice`. Then build in this order: seller identity and tax invoice with PDF (L),
mark-paid (M), trial/past-due job (M), email (M), Razorpay (L).

## Onboarding and data migration

| Item                                                                                                                                                                                                                                  | Status  | Evidence                                                                | Size |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- | ----------------------------------------------------------------------- | ---- |
| Provision tenant from platform API: company, roles, subscription, owner invitation in one call                                                                                                                                        | done    | `platform/tenants.controller.ts:100-140`, `provisioning.service.ts:320` | -    |
| Owner invitation email actually delivered (see Blockers: SMTP). In production the accept link is not returned to the caller, so a failed send means no link; use "resend" after SMTP is set, or hand over the link from the logs      | partial | `invitation.service.ts:100-125` (`acceptUrl` only outside production)   | S    |
| Owner first login: accept link, choose username and password, signed in, then the six-step wizard (company, GST, financial year, bank, users, review); only `POST /api/onboarding/complete` sets `isOnboarded`                        | done    | `modules/onboarding/onboarding.types.ts:8`, `e2e/onboarding.spec.ts`    | -    |
| Forgot-password link on the login page                                                                                                                                                                                                | missing | `handoff/2026-10-17-main-audit-fixes.md` Half-done                      | S    |
| Bulk CSV import: customers, suppliers, products, raw materials, opening balances, opening stock, HSN; validated first, 5,000 rows and 5 MB cap, templates per type                                                                    | done    | `modules/imports/imports.types.ts:11-19`                                | -    |
| Excel (.xlsx) import. CSV only; the client will send spreadsheets, so give them the CSV templates and a one-page guide                                                                                                                | missing | `imports.controller.ts:30`                                              | M    |
| Water-plant fit: confirm the item master handles bottles, jars, caps, preforms and labels, batch and expiry, BIS/FSSAI fields, returnable jar deposits, route-wise distribution and the 18% / 12% HSN rates (22011010 packaged water) | unknown | `modules/product`, `modules/raw-material`                               | M    |
| Opening balances for AR/AP bill-by-bill (outstanding invoices), not only ledger totals                                                                                                                                                | unknown | `imports.service.ts:344-410`                                            | M    |
| Opening GST and TDS carry-forward, ITC ledger opening                                                                                                                                                                                 | unknown | `modules/gst-returns`, `modules/tds`                                    | M    |
| Dry-run the whole migration on a copy of the client's real data in a throwaway tenant before go-live                                                                                                                                  | missing | -                                                                       | M    |
| E-invoice and e-way bill: fixture provider only; needs a GSP if the client's turnover requires e-invoicing (over Rs 5 crore)                                                                                                          | missing | `STATUS.md` Simulator table, `modules/e-invoice/providers`              | L    |

## QA plan

How to run (`docs/runbooks/local-run.md`, `Makefile`):

1. `make install`, `make db`, set `apps/api/.env`, `prisma migrate deploy`, `make seed`, `make dev`.
2. `npm run typecheck`, `npm run lint`, `npm test` (vitest: API integration, 125 spec files in
   `apps/api/test/integration/`, plus web and `packages/shared/test`). Last recorded 1,219 API tests
   passing at `916b492`; re-run on `main`.
3. `make e2e` runs Playwright in `e2e/` (`smoke.spec.ts`, `platform.spec.ts`, `login.spec.ts`,
   `onboarding.spec.ts`); it starts api and web itself. Not run in the audit environment.
4. Full stack in containers: `docker compose --profile full up` (services postgres, api, worker, web).
5. CI (`.github/workflows/ci.yml`): static, migrations gate, API tests, e2e.

| Item                                                                                                                                             | Status  | Evidence                                   | Size |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------- | ------------------------------------------ | ---- |
| Green CI on `main` plus a fresh local run of all suites                                                                                          | unknown | `STATUS.md` (last local record 2026-10-05) | S    |
| Web unit tests are thin (a handful of files); no tests for billing screens                                                                       | partial | `apps/web/src/**/*.test.*`                 | M    |
| Rehearsal on a staging tenant on the live stack: provision, invite, accept, wizard, import, one sales cycle, GST return prepare, backup, restore | missing | -                                          | M    |
| Scripted client scenario for a water plant: raw material GRN, production run, finished goods, dispatch, invoice, receipt, month-end              | missing | -                                          | M    |
| Load check: 3 GB RAM, 2 CPUs cap and the slow-screen finding (10 s Prisma pool wait)                                                             | partial | ROADMAP R-65, `AS-BUILT.md` defect 7       | S    |
| Security: cross-tenant tests exist per module; re-run `docs/security/` checklist before a second tenant                                          | partial | `docs/security/`                           | S    |

## Owner actions

Only a human can do these.

- [ ] Sign the client: order form, subscription terms, data-processing and data-handling terms
      (`data-handling.md`), SLA and downtime expectations, price and billing day.
- [ ] Decide the price: confirm plan (Growth fits production, accounts, field app) and set
      `negotiatedMonthlyPrice`; decide GST at 18% added on top, and an advance versus arrears model.
- [ ] Platform company billing identity: GSTIN, registered address, bank account, UPI id, invoice
      prefix, financial year. Decide where tax invoices are raised until the code exists.
- [ ] Resend account: verify the sending domain (DNS SPF/DKIM/DMARC), create the API key, choose
      `RESEND_FROM`; or SMTP credentials if SMTP stays the path.
- [ ] DNS: tenant hostname (if white-label or per-tenant), mail domain records, optional status page.
- [ ] Payment gateway: Razorpay account with KYC, subscription or payment-link product enabled, keys
      and webhook secret (`PLATFORM_GATEWAY_WEBHOOK_SECRET`) for the platform account. Separate from the tenant's own gateway.
- [ ] GSP account (e-invoice, e-way bill) and the client's GST portal API credentials, if required.
- [ ] WhatsApp Business (Meta app, verified business, templates) and SMS (MSG91 with DLT sender and
      template registration); both are optional for day one.
- [ ] Off-host backup target: an object-storage bucket with versioning and a 35-day lifecycle, and its keys.
- [ ] Monitoring: Sentry project DSN, an uptime monitor, and an on-call contact.
- [ ] Offline, safe copy of `DATA_ENCRYPTION_KEY` and the platform admin credentials.
- [ ] Named human approver for the auth, tenancy, payment and filing changes in the deploy
      (`CLAUDE.md` Definition of done).
- [ ] Get the client's source data: customer, supplier and item lists, opening stock count, trial
      balance and outstanding bills as of the cut-over date; agree the cut-over date and financial year.
- [ ] Review the client's statutory position (GST registration, FSSAI, BIS, EPR for plastics) with their accountant.
