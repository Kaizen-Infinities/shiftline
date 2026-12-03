# R-66 — Returnable containers: container ledger and optional deposit

Size L. Depends on none. Motivating case: 20 L water jars; the feature is generic (jars, crates, cylinders, drums, pallets).

## Goal

Any tenant that sends out containers it expects back must know, per customer, how many are still out and (optionally) how much deposit it holds. A tenant that does not use this sees none of it.

## Principle

Nothing is hard-coded: "returnable" is a flag on any item, deposit handling is a tenant setting, and the whole module is off unless the `returnable-containers` feature key is in the plan or a `FeatureFlagOverride` (registered in `packages/shared` `FEATURES`, module added to nav gating).

## Scope

- Item master: `Product.isReturnable` marks a container item. A sellable item points at its container through `Product.containerProductId` (nullable self-reference), so a line of "20 L water x 30" issues 30 of the container item. `Product.containerDeposit Decimal?` is the default deposit per unit (null = no deposit).
- Deposit amount resolution, first match wins: `CustomerContainerRate` (customer override), `CustomerType` override (`CustomerTypeContainerRate`), item `containerDeposit`. Overrides are optional rows.
- `ContainerMovement` (append-only ledger): `customerId`, `containerProductId`, `movementType ISSUED | RETURNED | WRITTEN_OFF | ADJUSTMENT`, `quantity`, `movementDate`, links to invoice, invoice item or dispatch, `remarks`. Written inside the invoice or dispatch transaction (issue) and by "Record return". Corrections are `ADJUSTMENT`; cancelling an invoice writes the opposite row via `cancellationService`. Balance is computed, never stored.
- `ContainerDeposit` (only when deposits are on): customer, container item, per-unit amount, quantity, amount, `status HELD | REFUNDED | FORFEITED`, voucher and invoice links.
- Accounting: provisioning creates a `Security Deposits - Returnable Containers` liability ledger (it is a company-wide default, in `provisionTenant`). Separate collection posts Dr Cash/Bank, Cr that ledger via `safeCreateVoucher`. Charged-on-invoice mode adds a non-taxable deposit line on the invoice credited to the same ledger. No revenue or GST while refundable.
- Forfeiture/write-off (setting-driven): an unreturned container past the tenant's N days is raised as a normal sales invoice for the container item. HSN and GST rate come from the item master, numbered by `documentNumberService`, taxed by `gst.calc.ts` (Bill of Supply for unregistered tenants); the deposit is adjusted against it. Never forfeited without that invoice. Automatic mode is a suggestion list a user confirms.
- Screens: customer "Containers" tab, return dialog, balances report, deposit dialogs.

## Settings and defaults

| Setting                               | Type                      | Default       | Where edited                                                       |
| ------------------------------------- | ------------------------- | ------------- | ------------------------------------------------------------------ |
| Returnable containers enabled         | feature key / override    | off           | Plan, platform console; onboarding step "How you sell" turns it on |
| Deposits enabled                      | bool                      | off           | Onboarding step, Settings > Containers                             |
| Deposit mode                          | `ON_INVOICE` / `SEPARATE` | `SEPARATE`    | Onboarding step, Settings                                          |
| Deposit per unit                      | item field                | none          | Item form (template can prefill)                                   |
| Override per customer / customer type | rate rows                 | none          | Customer form, Customer type form                                  |
| Write-off after N days                | int or null               | null (off)    | Settings > Containers                                              |
| Write-off mode                        | `SUGGEST` / `AUTO_DRAFT`  | `SUGGEST`     | Settings                                                           |
| Container nudge in reminders          | bool                      | on if R-68 on | R-68 settings                                                      |

Stored in a tenant-scoped `ContainerSettings` row (one per tenant, created by provisioning with the defaults above).

## Out of scope

Per-physical-container serials or QR, refunds through a gateway, stock of own empties (normal stock adjustment).

## Data model and API

Models `ContainerMovement`, `ContainerDeposit`, `ContainerSettings`, rate-override rows; all tenant-scoped, ledgers in `AUDITED_MODELS`, new migration (`prisma migrate dev --name returnable_containers`). Module `modules/returnable-containers` (routes, controller, service, validation) mounted in `index.routes.ts`: balances, movements, returns, adjustments, deposits (collect/refund), write-offs, settings. Permissions `returnable-containers.view/create/edit/refund/forfeit/settings`, in the `sales` feature or its own key. Socket event via `emitToTenant`.

## Tests

Happy path: invoice issues N once (redelivery safe); return reduces balance; deposit resolution order (customer, type, item); on-invoice vs separate deposit posts balanced vouchers; write-off raises a numbered invoice with HSN/rate from the item; unregistered tenant gets a Bill of Supply; cancelled invoice reverses issues. Rejections: non-returnable item, quantity <= 0, return above held, refund above deposit, write-off with N unset, closed period, ledger rows cannot be updated or deleted. Feature off: routes return the entitlement error. Cross-tenant: a foreign `companyId` customer, movement or setting returns nothing.
