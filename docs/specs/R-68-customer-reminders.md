# R-68 — Customer reminders (rules engine)

Size M. Optional link to R-66 for a container-out nudge. Motivating case: payment and refill nudges for a water plant; the engine is generic.

## Goal

Send the right reminder at the right time through whichever channel the tenant has connected, and give staff a call list when none is.

## What already exists (not rebuilt here)

The senders are live code: SMS (`modules/sms`, `smsService.sendTemplateQueued()`, DLT templates, daily cap, `jobs/sms.job.ts`), WhatsApp (`modules/whatsappservice`, `WhatsappService.sendTemplateMessage`, `WhatsappConfig`) and email (`utils/mailer.ts` with `EmailConfig`). A tenant may have none, some or all configured. This spec adds only the rules engine, queue, log and screens on top of them.

## Relation to R-24 and R-25

This is the lean R-25 (dunning): one message per invoice per threshold from existing ageing data. R-25 later adds promise-to-pay, escalation and interest on this log and queue. R-24 (credit limit enforcement) is separate and unaffected.

## Scope

- Feature key `reminders` (plan / `FeatureFlagOverride`); off means no sweep, no screens.
- Reminder types, each enabled per tenant: `PAYMENT_DUE` (lead days before due), `PAYMENT_OVERDUE` (tenant-entered list of thresholds in days, plus an optional repeat interval after the last), `REFILL_DUE` (last delivery + customer frequency, lead days), `SERVICE_DUE` (`CustomerServiceSchedule`), `CONTAINER_OUT` (R-66, N days).
- Channel priority: an ordered list chosen from channels the tenant has connected; the engine tries the next on failure and skips unconnected ones. Nothing connected: rows stay `DUE` and appear in the in-app call list (Mark called / Dismiss with note).
- Templates: `ReminderTemplate` per type and channel with variables (`{customerName}`, `{amount}`, `{invoiceNo}`, `{dueDate}`, `{companyName}`, ...) validated against a per-type whitelist; editable in Settings; SMS reuses `SmsTemplate` for the DLT id. Industry templates (R-70) seed defaults, saved inactive until a DLT id exists.
- Per-customer: `reminderOptOut` (and per-channel flags) and `reminderFrequencyDays` override (minimum days between reminders of a type); opted-out customers appear on the call list marked "do not message".
- Quiet hours: tenant window, messages deferred to its end, not dropped.
- `ReminderLog` with the unique key `(companyId, customerId, type, dueDate, sourceId)` makes reruns and redelivery idempotent.

## Settings and defaults

| Setting                          | Type                        | Default                       | Where edited                                |
| -------------------------------- | --------------------------- | ----------------------------- | ------------------------------------------- |
| Reminders enabled                | feature key                 | off                           | Plan / console; onboarding step "Reminders" |
| Types enabled                    | set                         | none                          | Onboarding, Settings > Reminders            |
| Lead days (due, refill, service) | int per type                | empty (tenant enters)         | Settings                                    |
| Overdue thresholds               | int list                    | empty (tenant enters)         | Settings                                    |
| Repeat interval                  | days                        | empty (no repeats)            | Settings                                    |
| Quiet hours                      | time window, tenant tz      | empty (tenant enters)         | Settings                                    |
| Channel priority                 | ordered subset of connected | none (tenant orders them)     | Onboarding, Settings                        |
| Templates                        | text with variables         | industry template or built-in | Settings                                    |
| Customer opt-out / frequency     | customer fields             | off / none                    | Customer form                               |

Stored in tenant-scoped `ReminderSettings`. No business value ships as a default: a reminder type cannot be enabled until the tenant has entered its timings (validation rejects it), and with no channel ordered, due reminders go to the in-app call list.

## Out of scope

Two-way replies, promise-to-pay and escalation (R-25), credit blocking (R-24), voice, marketing broadcasts.

## Data model, API, jobs

Models `ReminderSettings`, `ReminderTemplate` (`@@unique([companyId, type, channel])`), `ReminderLog`, `CustomerServiceSchedule`; customer fields above. Module `modules/reminders`: due list, handle, settings, templates, log, service schedules; keys `reminders.view/handle/settings`. pg-boss `sales.reminders.fanout` daily, one `sales.reminders.sweep` per tenant under `runAsTenant`, registered in `jobs/index.ts` and `TENANT_QUEUES`; never `node-cron`.

## Tests

One log row and one queued message per type; same-day rerun sends nothing; opt-out listed not sent; quiet hours defer; channel fallback on failure; no channel leaves `DUE`; paid invoice drops out; per-customer frequency respected. Rejections: unknown template variable, invalid quiet window, negative frequency, handling another tenant's row. Cross-tenant: sweep for A never reads B.
