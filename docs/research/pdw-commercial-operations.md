# Packaged drinking water (PDW): commercial and delivery operations

Research note, 2026-12-03. Web search was shallow: most sources are vendor marketing pages, project-report sites and slide decks. No forum threads (Reddit/Quora/YouTube) were retrievable. Items marked **[UNVERIFIED]** are vendor claims or common industry knowledge that need owner interviews.

## 1. Sales channels

| Channel                           | How it works                                                                                                                                           | Evidence / uncertainty                                                                                                                                                                   |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Home/office 20 L jar subscription | Route-based, daily/alternate-day/weekly auto-refill; jar deposit; empties swapped at the door; monthly or prepaid billing. Steadier than bottle sales. | [MilkMaster](https://milkmaster.co/industries/water-delivery), [Rekart guide](https://rekart.io/?p=25916), [Bajaj Finserv plan](https://www.bajajfinserv.in/mineral-water-business-plan) |
| Distributors/dealers              | Territory, margin per case/jar, credit terms, breakage/return policy and branding support should be agreed in writing.                                 | [Startupflora](https://startupflora.com/post/water-bottle-dealership). No verified margin %. **[UNVERIFIED]** typical 8-15% on bottles, 20 L jar Rs 5-10 per jar.                        |
| Retailers                         | Sold through distributors; cases of 200 ml-2 L; schemes like free cases per slab.                                                                      | **[UNVERIFIED]** no source found for scheme structures.                                                                                                                                  |
| HoReCa, institutions, corporates  | Bulk, separate B2B accounts, PO-referenced GST invoices, 7/15/30-day credit with reminders.                                                            | [MilkMaster](https://milkmaster.co/industries/water-delivery)                                                                                                                            |
| Events/weddings                   | Demand peaks Mar-Jun and at weddings/fairs/festivals; short-term jar and bottle orders, returns of unused stock.                                       | [Bajaj Finserv](https://www.bajajfinserv.in/mineral-water-business-plan) (market report cited there)                                                                                     |
| Private label / co-packing        | Other brands bottled at the plant.                                                                                                                     | No source found. **[UNVERIFIED]** needs BIS/FSSAI of the brand owner and the plant.                                                                                                      |

Unit economics hint: a 20 L jar costs about Rs 10 to fill and sells at Rs 30-50; jar life about 40 rounds ([SlideShare deck](https://www.slideshare.net/slideshow/packaged-drinking-wa/25116770), age unclear). Replacement of a jar is quoted at Rs 200-400 by a vendor ([Rekart](https://rekart.io/?p=25944)).

## 2. Delivery operations (what software must model)

- Routes/zones with stop sequence; daily run sheet per driver on mobile; load-out and load-in counts of full and empty jars, mismatch flagged ([Waterjarwala via eLogii](https://elogii.com/blog/water-delivery-management-software)).
- Collection on delivery (cash/UPI), reconciled daily against the run sheet ([Rekart](https://rekart.io/?p=25916)).
- Empty jar return per delivery, per-customer jar balance, overdue-jar alerts, security deposit ledger with approved refund ([MilkMaster](https://milkmaster.co/industries/water-delivery)).
- Prepaid wallet with auto-deduction per delivery and low-balance alerts by WhatsApp/SMS; prepaid coupon books with expiry ([Rekart](https://rekart.io/?p=25944)). Bisleri refunds the deposit at empty pickup ([Bisleri policy](https://bisleri.com/cancel-refund-policy)).
- Recurring weekly/monthly invoices ([Trakop](https://www.trakop.com/?p=13340)); pauses, skips, one-off add-ons.
- Orders by WhatsApp/phone: vendors now sell a WhatsApp agent for orders, pauses and plan changes ([Rekart](https://rekart.io/?p=25916)).
- Missed delivery handling: named as a gap in basic tools ([eLogii](https://elogii.com/blog/water-delivery-management-software)).

## 3. Owner pain points

Evidence is mostly indirect (vendor pages describing the problem they sell against).

- Jar loss: lost/unreturned jars come straight out of margin ([NIIR project report site](https://www.niir.org/profile-project-reports/profile/1436/packaged-drinking-water-soda-water-pet-bottles-manufacturing-plant-detailed-project-report-profile-business-plan-industry-trends-market-research-survey-manufacturing-process-machinery-raw-materials-feasibility-study-cost-project.html/&prid=)).
- Cash leakage between billing and delivery; morning reconciliation firefighting ([Rekart](https://rekart.io/?p=25916)).
- Paper diaries/spreadsheets cause missed deliveries and record errors ([eLogii](https://elogii.com/blog/water-delivery-management-software)).
- Credit overdue: corporate/dealer credit needs reminders ([MilkMaster](https://milkmaster.co/industries/water-delivery)); no owner testimony found. **[UNVERIFIED]**
- Seasonality: peak Mar-Jun and weddings, slow in winter ([Bajaj Finserv](https://www.bajajfinserv.in/mineral-water-business-plan)). Forecasting and stockout pain: only vendor claims of inventory reports ([Trakop](https://www.trakop.com/?p=13340)).
- Staff management: scaling needs more drivers and routes ([eLogii](https://elogii.com/blog/water-delivery-management-software)).
- Compliance: BIS/FSSAI licence of the supplying plant matters to distributors ([Bajaj Finserv](https://www.bajajfinserv.in/mineral-water-business-plan)).

## 4. Existing software

| Product                                                                                                                                                                                                                   | Type                       | Features seen                                                                                                                            | Pricing                                     |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| [MilkMaster](https://milkmaster.co/industries/water-delivery)                                                                                                                                                             | Jar/can delivery SaaS      | Jar balances, deposit ledger, overdue alerts, auto-refill, zone routing, run sheet, B2B credit invoices, QR jar tracking (optional), API | Not published                               |
| [Rekart](https://rekart.io/?p=25916)                                                                                                                                                                                      | Subscription commerce      | White-label customer app, WhatsApp AI agent, rider app, route plan, proof of delivery, daily collection reconciliation, deposit ledger   | Not published                               |
| [Trakop](https://www.trakop.com/?p=13340)                                                                                                                                                                                 | Delivery software          | Driver app, recurring invoices, inventory reports                                                                                        | Not published                               |
| Waterjarwala ([review](https://elogii.com/blog/water-delivery-management-software))                                                                                                                                       | India jar app              | Web+mobile, invoices, load/unload tracking; weak routing, no integrations                                                                | Free tier + 3 paid plans, prices not stated |
| [GoPaani](https://www.g2.com/products/gopaani/reviews), [Tankly](https://www.capterra.in/software/1074934/Tankly), [Sodapp](https://www.capterra.in/software/1114302/Sodapp)                                              | Listings                   | Customer app for tracking jar deliveries                                                                                                 | Not retrieved (G2/SaaSworthy returned 403)  |
| [MonthlyCards](https://www.softwaresuggest.com/monthlycards)                                                                                                                                                              | Generic subscription cards | Card/coupon style monthly billing                                                                                                        | Free tier; paid about USD 3/month           |
| Consumer apps ([BookWater](https://apps.apple.com/in/app/bookwater/id6504743167), [Blue Drop](https://apps.apple.com/in/app/blue-drop/id1624943138), [AGUA India](https://apps.apple.com/jp/app/agua-india/id1503679371)) | B2C ordering               | Wallet, deposit via NEFT/IMPS, orders                                                                                                    | n/a                                         |
| DrinkPrime ([Inc42](https://inc42.com/startups/how-drinkprime-grew-to-%E2%82%B970-4-cr-by-turning-ro-into-a-service-model/))                                                                                              | RO-as-a-service            | IoT purifier rental Rs 350-359/month                                                                                                     | Consumer price, not software                |

General ERPs (Tally add-ons, Vyapar, Zoho, BUSY, Marg): **not researched successfully**; assumed to lack jar-balance, deposit and route-sheet concepts. **[UNVERIFIED]**
Competitor price range: **no published INR price found** for jar-delivery SaaS; vendors quote on demo. Treat any range as unknown; the one hard datapoint is a USD 3/month generic card tool.

## 5. Add-on lines

- RO purifier sales plus AMC: recurring revenue; one Chennai listing claims 30-50 AMC contracts and 6,000 customers ([Smergers](https://www.smergers.com/business/profitable-water-purifiers-business-for-sale-in-chennai-india/3f1o3/)); franchise Rs 10-20 lakh ([RO Care](https://rocareindia.com/franchise-opportunity.php)).
- Dispenser rental/sale: no source; **[UNVERIFIED]**, fits deposit and asset tracking.
- Ice and soda: only equipment listings found (ice block machine about Rs 6 lakh, [IndiaMART](https://m.indiamart.com/sarah-aqua-soft)); demand and margin unknown.

## 5b. Bulk water (tanker and cans) to businesses

Research here is thin: one search round plus the Tankerwala listing. Everything marked **[UNVERIFIED]** is inference.

- Pricing models seen: per trip by tanker size and distance. Bengaluru capped 12,000 L at Rs 1,200 within 10 km, with no cap beyond; one owner puts a 40+ km round trip at about Rs 1,900 cost ([Inkl/Bengaluru](https://inkl.com/news/water-tanker-price-capped-at-a-maximum-of-1200-within-a-10-km-radius), [The Hindu via PressReader](https://www.pressreader.com/india/the-hindu-bangalore-9WW1/20240308/281633900199873)). Pune old city Rs 700-1,200 per tanker ([Punekar News](https://www.punekarnews.in/?p=247655)). Kerala municipal slot: base price within 30 km round trip, pumping extra ([Smart TVM](https://smarttvm.tmc.lsgkerala.gov.in/default/index/watertanker)). Aggregator page quotes Rs 900-1,500 per 6,000 L (potable) vs Rs 1,600-2,100 (construction), low reliability ([TradeIndia](https://www.tradeindia.com/products/5000ltr-water-tanker-service-5143151.html)). Per-kilolitre, minimum-charge and contract-rate structures: **[UNVERIFIED]**, no source found; potable packaged-plant water sold in bulk is priced above raw tanker water.
- Quantity and proof: tanker nominal capacity is the norm; flow meter or weighbridge use **[UNVERIFIED]**. Tankerwala confirms delivery by OTP (also to a gatekeeper number), live tracking and consumption history ([App Store](https://apps.apple.com/in/app/tankerwala/id1541213716)).
- Billing: scheduled week/month/year bulk orders ([Tankerwala](https://apps.apple.com/in/app/tankerwala/id1541213716)); trip-wise lines rolled into a monthly GST invoice per customer is standard B2B practice **[UNVERIFIED]**.
- Fleet ops software: Tankly (booking, driver tracking, auto run sheets; [Capterra](https://www.capterra.in/software/1074934/Tankly)); Watsoo water transport (AIS-140 GPS, fuel sensor, trip scheduling, deviation alerts; [Watsoo](https://watsoo.com/water-transport-management-system.php)); Uffizio (tanker tracking, maintenance reminders, future trip scheduling; [Uffizio](https://uffizio.com/?p=6005)); TMS Mitra (digital trip sheets, driver expenses, billing; [Sagar Infotech](https://www.sagarinfotech.com/transport-management-software/fleet-management-software)); DIMTS runs municipal tanker platforms for Delhi Jal Board and Hyderabad ([DIMTS](https://dimts.in/solid-waste-management.aspx)). Prices not published. Vehicle document expiry (FC, permit, insurance, PUC) reminders: no source confirmed; own vs hired tanker economics: **[UNVERIFIED]**.
- Cans (5/10/20 L) vs 20 L jars: MilkMaster tracks 20/10/5/1 L jars as separate SKUs ([MilkMaster](https://milkmaster.co/industries/water-delivery)); treat cans as returnable containers with their own deposit and balance.

## 6. Feature table

| Need                                                                                                      | Who feels it                    | What competitors offer                                    | Priority |
| --------------------------------------------------------------------------------------------------------- | ------------------------------- | --------------------------------------------------------- | -------- |
| Customer-wise jar balance and deposit ledger (issue, return, loss, refund)                                | Owner, accounts                 | MilkMaster, Rekart                                        | Must     |
| Driver run sheet with load/unload reconciliation of full and empty jars                                   | Dispatcher, driver              | MilkMaster, Waterjarwala                                  | Must     |
| Daily cash/UPI collection reconciliation per driver                                                       | Owner, accounts                 | Rekart                                                    | Must     |
| Subscription schedules with pause/skip and auto monthly invoice (GST)                                     | Home/office customers, accounts | MilkMaster, Trakop, Rekart                                | Must     |
| Prepaid wallet and coupon books with expiry, low-balance alert                                            | Customers, owner                | Rekart, MilkMaster (partial)                              | Must     |
| Credit terms, overdue ageing and reminders for dealers/corporates                                         | Accounts, sales                 | MilkMaster                                                | Must     |
| WhatsApp/phone order capture and bill/reminder messages                                                   | Customers, call desk            | Rekart (AI agent)                                         | Should   |
| Distributor/dealer territory, price lists, slab schemes, target incentives                                | Sales head, dealers             | Not seen in jar tools; Waterjarwala weak                  | Should   |
| Route/zone planning, sequence, missed-delivery follow-up                                                  | Dispatcher                      | Basic in most; Rekart route optimisation                  | Should   |
| Seasonal demand forecast and stock plan (Mar-Jun peak)                                                    | Owner, production               | Only generic inventory reports                            | Should   |
| Customer app with order tracking                                                                          | Customers                       | GoPaani, Rekart, consumer apps                            | Could    |
| GPS/photo proof of delivery                                                                               | Owner                           | Rekart                                                    | Could    |
| QR/barcode jar tracking                                                                                   | Owner                           | MilkMaster optional                                       | Could    |
| Dispenser rental, RO AMC contracts and service visits                                                     | Service team                    | Not seen in jar tools                                     | Could    |
| Event/wedding orders and unused-stock returns                                                             | Sales                           | None seen                                                 | Could    |
| Private-label/co-packing batches                                                                          | Owner                           | None seen                                                 | Could    |
| Tanker/bulk rate card: per trip by size, distance slab, minimum charge, per-customer contract rate        | Sales, B2B customers            | Tankerwala locality pricing; Tankly bookings              | Must     |
| Trip sheet per tanker: driver, load litres, source, delivery site, OTP/photo proof, fuel and trip expense | Dispatcher, driver, accounts    | Tankly run sheets, TMS Mitra, Watsoo                      | Must     |
| Monthly consolidated B2B invoice from trips and can deliveries                                            | Accounts, corporates, builders  | Tankerwala schedules; MilkMaster PO invoices              | Must     |
| Recurring B2B dispatch schedule (weekly/monthly) with amend cut-off                                       | Dispatcher                      | Tankerwala, Uffizio                                       | Should   |
| Own vs hired tanker register; vehicle FC/permit/insurance/PUC expiry reminders; maintenance               | Fleet manager                   | Uffizio maintenance reminders; expiry feature unconfirmed | Should   |
| Flow meter/weighbridge reading capture against trip                                                       | Owner, B2B customer disputes    | None confirmed                                            | Could    |
| GPS/AIS-140 tracking and fuel sensor                                                                      | Owner                           | Watsoo, Uffizio                                           | Could    |
| Returnable can (5/10 L) SKUs with deposits                                                                | Dispatcher                      | MilkMaster                                                | Should   |

## Gaps to close with owner interviews

Per-kilolitre and contract tanker rates, flow-meter use, vehicle document tracking, real distributor margins and credit days, scheme structures, jar loss rates, cash shortage norms, Tally/Busy/Marg workarounds, SaaS pricing.
