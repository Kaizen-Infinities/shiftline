# R-70 — Water plant tenant profile

Size M. Depends on R-66, R-68, R-69 for the data it seeds (it can ship first with those parts
empty). Everything runs through `provisioningService`, not seeds.

## Goal

A new water-plant tenant should open its first day with its units, bottle and jar items, bills of
material, reminder templates and a sidebar that has no injection-moulding screens. Today
`provisionTenant()` gives every tenant the same generic roles, UOMs (`DEFAULT_UOMS`), numbering and
a Starter plan.

## Scope

- `Company.industryProfile` enum `GENERAL | WATER_PLANT` (default `GENERAL`, so existing tenants
  are untouched). `ProvisionInput.industryProfile` selects it; the platform API and onboarding
  wizard (`modules/onboarding`, new first step "What does your business make?") pass it. Changing
  it after onboarding completes is refused; a platform admin can re-apply templates only through
  an idempotent "apply profile" call.
- A profile is code, `profiles/water-plant.ts` registered in a `PROFILES` map, applied inside
  `provisionTenant()` after roles and UOMs, in the same `runAsTenant` transaction. It is
  idempotent: every row is created by its business code only if absent, never overwritten.
- Seeds: UOMs (`BTL` bottle, `JAR`, `CSE` case, `LTR` already present; `GRS` gross if wanted);
  items by code, tenant-scoped, with HSN and GST rate defaults copied from the starter table
  (`gst/hsn-starter.ts`, packaged drinking water): finished goods `W200`, `W500`, `W1000`
  (cases or bottles, per question below), `JAR20`; returnable flag and container link on the
  jar water SKU (R-66); materials `PREFORM-*` per size, `CAP`, `LABEL-*`, `SHRINK-FILM`, `JAR-CAP`;
  `ProductType` and shelf life set (R-69); BOM templates per SKU (preform, cap, label, film per
  bottle or case) with quantities marked as defaults to confirm, not facts; reminder templates
  for R-68 (`ReminderTemplate`; SMS bodies saved inactive until a DLT id is entered); numbering
  series including the `BATCH` type.
- Plan: `WATER-PLANT` added to `PLAN_TIERS` in `packages/shared/src/features.ts` (the code
  `ensurePlans()` upserts, merging features, never removing), with features `core, sales,
purchase, inventory, accounts, gst-compliance, insights` and a small `production` slice; the
  `shop-floor` feature (moulding, OEE, machine telemetry) and `field-app` are absent. Hidden
  means the existing entitlement check hides the nav and the API refuses it; a new
  `production-lite` feature key may be added so production orders, BOM and daily plans stay while
  machines, moulds, OEE and telemetry do not. Subscription is created on that plan by provisioning.
- Roles: the existing role defs stay; the profile adds no new roles.
- Onboarding: after the profile step, the owner reviews the seeded items and BOMs in the
  existing wizard steps; `POST /api/onboarding/complete` is unchanged and remains the only
  place `isOnboarded` is set.

## Out of scope

Other industry profiles (the map is the extension point), per-tenant custom profile editor,
migration of live tenants, pricing of the plan (platform admin sets it through plans API),
mould/machine data for water plants (blow-moulding is not in scope).

## Data model changes

`Company.industryProfile` (enum, default `GENERAL`). No new tables. Plan row `WATER-PLANT` comes
from `ensurePlans()`. Profile seeds write existing tenant-scoped models only; no business code is
global (`@@unique([companyId, code])` holds, lookups via `byCode`). New migration.

## API and permissions

`POST /api/platform/tenants` and `POST /api/platform/tenants/:id/apply-profile` accept
`industryProfile` (both already `requireSuperAdmin`); `GET /api/onboarding/state` returns it;
`PUT /api/onboarding/profile` (before completion). No new permission keys beyond those of the
specs it seeds; any new feature key is added to `FEATURES` with its modules.

## Screens (Tailwind)

Onboarding profile step with two cards, a platform console tenant form field and "applied
profile" badge, and the hidden-screen behaviour checked in the sidebar. Onboarding e2e updated.

## Jobs

None.

## Tests

Provision a `WATER_PLANT` tenant: expected UOMs, items, BOMs, templates, plan and subscription
exist; applying twice changes nothing and keeps edits; sidebar and API refuse a moulding/OEE
route (403 with the entitlement error, not a raw message); a `GENERAL` tenant is unchanged.
Rejections: unknown profile, change after `isOnboarded`, non-admin apply. Cross-tenant: two
tenants provisioned in one run never share item or template rows; a `runAsTenant` seed for A
never writes B.

## Open questions for the client

- Exact SKU list and pack sizes (bottles per case, jars per crate)?
- Do you blow your own bottles from preform, or buy empty bottles?
- Bill of materials per case: preform, cap, label and film quantities?
- Is the business GST-registered, or does it issue Bills of Supply?
- Do you also sell by-products or dispensers that need items?
