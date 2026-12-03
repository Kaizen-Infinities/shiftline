# R-67 — Customer pricing and quantity schemes

Size L. Depends on none. Absorbs only the price-list part of R-43. Motivating case: distributors, shops and households paying different rates plus "buy 10, get 1 free".

## Goal

Let a tenant price the same item differently by customer or customer type, and run quantity schemes. All of it is optional: a tenant with no price lists and no schemes behaves exactly as today (`Product.rate` and `gradeRates`).

## Principle

Price lists and schemes are separate feature keys (`price-lists`, `schemes`) in `FEATURES`, switchable per plan or `FeatureFlagOverride`. Behaviour differences are settings or per-scheme fields.

## Scope

- `PriceList` with dated `PriceListItem` rows (rate per product, optional min qty), assigned to a `Customer` or `CustomerType` (`priceListId`). A customer-specific rate is a list owned by one customer, so one mechanism.
- Rate resolution, first match wins: customer rate valid on document date, customer list, customer-type list, `Product.gradeRates`, `Product.rate`. The server returns the source; a user may still override a line price as today. The resolution order is a fixed default; each tier simply does nothing when unset.
- `Scheme` with `type BUY_X_GET_Y | SLAB_DISCOUNT`, product scope, optional customer-type scope, validity. Per-scheme fields: `freeProductId` (null = same SKU, or any other SKU), `stackable Bool` (may combine with other schemes and a manual line discount), `priority` (order when stacking), `displayMode` override.
- Application: automatic on save of a sales order or invoice line, stored on the line (`schemeId`, `schemeFreeQty`, `schemeDiscount`); `schemes.override` permission removes it with a reason. The server never trusts a client discount.
- GST: free quantity is a zero-priced line that moves stock; the scheme discount reduces the paid lines' taxable value before `gst.calc.ts` splits tax (Bill of Supply path identical without tax). Totals, receivable and voucher use net values.
- Customer form: replace the unsaved free-text `priceList` with a select.

## Settings and defaults

| Setting                              | Type                                          | Default    | Where edited                              |
| ------------------------------------ | --------------------------------------------- | ---------- | ----------------------------------------- |
| Price lists enabled                  | feature key                                   | off        | Plan / console; onboarding "How you sell" |
| Schemes enabled                      | feature key                                   | off        | Plan / console; onboarding                |
| Schemes may stack                    | bool (per scheme `stackable`, tenant default) | false      | Settings > Pricing; scheme form           |
| Scheme discount display on documents | `PER_LINE` / `TOTAL`                          | `PER_LINE` | Settings > Pricing                        |
| Free item                            | per-scheme `freeProductId`                    | same SKU   | Scheme form                               |
| Allow users to override scheme       | permission                                    | off        | Role editor                               |
| Price change dates                   | per item row `validFrom/validTo`              | open-ended | Price list editor                         |

Stored in a tenant-scoped `PricingSettings` row (created by provisioning).

## Out of scope

Quotations and proforma (R-43), loyalty, scheme budgets, retroactive repricing, free items out of stock (rejected).

## Data model and API

`PriceList`, `PriceListItem`, `Scheme`, `SchemeSlab`, `PricingSettings`; `Customer.priceListId`, `CustomerType.priceListId`; item-line scheme columns. Codes `@@unique([companyId, code])`, lookups via `byCode`. Audited models, new migration. Module `modules/pricing`: price lists, items, schemes, `POST /api/pricing/resolve`, settings. Keys `price-lists.*`, `schemes.*`, `schemes.override`.

## Tests

Each resolution tier wins in order; X-get-Y adds the zero line (same and different SKU); slab bands; stacking on/off; per-line vs total display; tax on net value and totals tie to the voucher; Bill of Supply. Rejections: overlapping dates, `validTo` before `validFrom`, negative rate or qty, free product with no stock, slabs not ascending, unknown list, client-sent discount ignored. Feature off: entitlement error and old pricing. Cross-tenant: a foreign list, scheme or customer returns nothing and cannot be assigned.
