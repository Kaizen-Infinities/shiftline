# R-70 — Industry templates in onboarding

Size M. Depends on R-66..R-69 for the settings and data it can pre-fill (ships first with those parts omitted). Motivating case and first template: packaged drinking water.

## Goal

A new tenant should start usable without typing a master list. The onboarding wizard offers starter templates; the owner reviews and edits everything, then applies. Templates are data, not code branches.

## Scope

- Template files: one JSON file per industry under `apps/api/src/modules/onboarding/templates/` (e.g. `packaged-water.json`, `general.json`), validated by a zod schema at load. No industry name appears in service code. A template holds structure only: UOMs, item names and their returnable/container links, BOM shapes (which components, no quantities), reminder wording (R-68) and suggested feature toggles. It never carries prices, rates, HSN codes, GST rates, deposit amounts, shelf lives, BOM quantities, thresholds or any other business value: the owner enters those, and the wizard marks them as required blanks.
- Wizard: new step `template` (added to `ONBOARDING_STEPS`, before `review`; skippable, "Start empty" is the default). It lists templates with a preview. The owner ticks which sections to apply and edits rows inline, then confirms. Suggested feature toggles are shown as switches, not forced.
- Apply: `POST /api/onboarding/template/apply` with the owner's reviewed selection (the client sends edited content, the server re-validates against the schema, never trusts template ids alone). It calls `provisioningService` (`modules/platform/provisioning.service.ts`) helpers inside one `runAsTenant` transaction. Idempotent: every row is created by business code only if absent, never overwritten, so a second apply changes nothing and keeps owner edits. Applied template id and version are recorded on the company (`Company.appliedTemplates Json`) for display.
- Feature toggles apply as `FeatureFlagOverride` rows within what the plan allows; a plan's missing feature cannot be switched on by a template. Platform plans can additionally be created from template suggestions by an admin (no hidden plan per industry).
- Settings steps: the wizard also gains an optional "How you sell" step that sets R-66..R-69 tenant settings (containers and deposit, price lists and schemes, reminders and channels, batch tracking and format), with every business value left for the owner to enter; all editable later in their Settings screens.
- Platform admin: `POST /api/platform/tenants/:id/apply-template` (`requireSuperAdmin`) re-applies idempotently.
- `POST /api/onboarding/complete` is unchanged and still the only place `isOnboarded` is set. Existing tenants are untouched.

## Settings and defaults

| Setting                   | Type        | Default              | Where edited                                           |
| ------------------------- | ----------- | -------------------- | ------------------------------------------------------ |
| Template chosen           | template id | none ("Start empty") | Onboarding step `template`; later via console re-apply |
| Sections applied          | set         | all ticked           | Onboarding step                                        |
| Suggested feature toggles | overrides   | off until accepted   | Onboarding step, platform console                      |
| R-66..R-69 settings       | per spec    | per spec             | Onboarding "How you sell", Settings screens            |

## Out of scope

Other industries' content (add a JSON file), a template editor UI, migrating live tenants, plan pricing, moulding or machine data.

## Data model and API

`Company.appliedTemplates Json?`; no new tables. Writes existing tenant-scoped models only (`byCode`, `@@unique([companyId, code])`). New migration. Routes under `modules/onboarding`: `GET /api/onboarding/templates`, `GET .../templates/:id`, `POST .../template/apply`; platform apply-template route. Owner-only; no new permission beyond onboarding's.

## Tests

Apply the packaged-water template: expected UOMs, items, BOMs, reminder templates and settings exist; apply twice is a no-op and keeps edits; edited values from the client are persisted, not the file's. A plan missing a feature rejects that toggle. Rejections: unknown template, invalid edited row (bad HSN, duplicate code), apply after `isOnboarded` by a non-admin, schema-invalid JSON file fails the load test. Start-empty tenant is unchanged. Cross-tenant: two tenants applying in one run never share rows; a `runAsTenant` apply for A never writes B.
