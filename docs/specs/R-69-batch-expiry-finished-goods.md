# R-69 — Batch, manufacture date and expiry on finished goods

Size M. Depends on none. Overlaps R-19 only at the raw-material end. Motivating case: packaged drinking water labelling; applies to any tenant with shelf-life goods (food, pharma, chemicals).

## Goal

Track batches and best-before dates for items that need them; leave everything else untouched.

## Principle

Shelf life lives on the item, the batch code format is a tenant setting using the existing numbering series, FEFO is a switch, and printing is a choice. Feature key `batch-tracking` in `FEATURES`.

## Scope

- Item master: `Product.shelfLifeDays Int?` and `Product.trackBatches Bool`. Only tracked items get batches.
- Production order: `manufactureDate`, `bestBeforeDate` (default = manufacture + item shelf life at completion; editable until completion). The batch code comes from `documentNumberService.next("BATCH", ...)`. Note `DOCUMENT_PREFIXES` is a code map keyed by doc type with no `BATCH` yet: add the default there, and the tenant-editable format (prefix, padding, per business place, per financial year) is the existing `DocumentSequence` row; a `batchCodePattern` setting (tokens such as `{PREFIX}{YY}{MM}-{SEQ}`) renders on top of it. An order may join an existing batch.
- `FinishedGoodsBatch` (`batchNo`, product, store, production order, dates, `qtyOnHand`, `@@unique([companyId, productItemId, batchNo, storeId])`); `FinishedGoodsStock.onHandQty` equals the sum of batches, written in one transaction. Pre-existing stock shows as `UNBATCHED`. `FinishedGoodsTransaction`, `SalesInvoiceItem` and `GoodsDispatchItem` get `batchId` (child rows when a line spans batches).
- FEFO: when on, `GET /api/finished-goods/pick-suggestion` orders by best-before then manufacture date and pre-fills picks; expired batches are rejected; departing from FEFO needs a reason. When off, picking is manual, and expiry is still enforced.
- Near-expiry report: batches within N days or past best-before, by product and store.

## Settings and defaults

| Setting                              | Type                                            | Default             | Where edited                                               |
| ------------------------------------ | ----------------------------------------------- | ------------------- | ---------------------------------------------------------- |
| Batch tracking enabled               | feature key                                     | off                 | Plan / console; onboarding step "How you sell" or template |
| Shelf life                           | per item, days                                  | none                | Item form (template can prefill)                           |
| Batch code format                    | prefix, padding, pattern via `DocumentSequence` | `B{YY}-{SEQ}`       | Onboarding step, Settings > Numbering                      |
| FEFO picking                         | bool                                            | on when tracking on | Settings > Inventory                                       |
| Block expired batches                | bool                                            | on                  | Settings                                                   |
| Near-expiry window                   | days                                            | 30                  | Settings                                                   |
| Dates printed on invoice and challan | set of batch, mfg, best-before                  | batch + best-before | Settings > Invoice (`InvoiceSetting`)                      |

Stored in a tenant-scoped `BatchSettings` row (provisioning creates defaults); print toggles extend `InvoiceSetting`.

## Out of scope

Raw-material lots and recall (R-19), quality holds (R-17/R-18), label printing or barcodes, automatic expiry write-off.

## Data model and API

`FinishedGoodsBatch`, `BatchSettings`, new columns above; audited, new migration. Extends `finished-goods-stock`, `goods-dispatch`, `sales-invoice` services; `GET /api/finished-goods/batches`, `near-expiry`, settings. Keys `finished-goods-batches.view/adjust`, `near-expiry-report.view/export`, in `inventory`.

## Tests

Completion creates a batch with correct best-before from item shelf life; format setting changes the code; FEFO on splits dispatch oldest first, FEFO off allows manual pick; totals equal stock; print toggles respected. Rejections: best-before before manufacture, expired batch, quantity above batch, picks not summing to line, date edits after completion, unknown batch. Concurrent last-case dispatch cannot oversell. Cross-tenant: foreign batch or store not returned or pickable.
