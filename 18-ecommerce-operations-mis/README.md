# CartVed Marketplace — Marketplace fulfilment and customer operations

Synthetic Excel 365 portfolio project, FY2025. 39,991 combined source rows across 11 tables, 3 dashboards, 18 KPIs.

## Use
Open the XLSX and choose a region in B3 on each dashboard. Formulas update from the compact Monthly_Rollup sheet. All monetary amounts in INR.

## Refresh
Raw_Data and Cleaned_Data are identical because generation is clean; no fabricated cleaning steps. From `data/`, run `python refresh_rollup.py Cleaned_Data` after updating CSVs. Replace all 48 rows of Monthly_Rollup with the resulting CSV (keep header/order), and update raw workbook tables if needed. Excel source edits alone do not update the rollup.

## Business assumptions
One SKU per order. GMV is transaction value, not platform revenue. Illustrative 12% commission on net GMV; platform contribution excludes other operating costs. First observed buyers are first fulfilled orders within dataset, not proven new lifetime customers. Reporting by order cohort.

No real people or companies. No native PivotTables, Power Query, Power Pivot or DAX; formula-driven reports and charts are the working alternative. Desktop Excel not tested.

## Business insights

All regions, FY2025. Synthetic observations, not real company results.

- Marketplace Sales / Orders placed: 10,200
- Marketplace Sales / Fulfilled orders: 9,669
- Marketplace Sales / Cancellation rate: 5.2%
- Marketplace Sales / Fulfilled GMV after discounts: ₹72,684,554.30
- Marketplace Sales / Net GMV after refunds: ₹66,460,295.10
- Marketplace Sales / Average order value: ₹7,517.28
- Delivery and Support / Deliveries: 9,669
- Delivery and Support / On-time delivery: 43.4%
- Delivery and Support / Average delivery days: 4.51
- Delivery and Support / Order return rate: 8.6%
- Delivery and Support / Support resolution rate: 95.6%
- Delivery and Support / Average resolution hours: 36.28
- Customers and Economics / First observed buyers: 2,358
- Customers and Economics / Repeat orders: 7,311
- Customers and Economics / Repeat order rate: 75.6%
- Customers and Economics / Marketing spend: ₹11,601,149.00
- Customers and Economics / Spend per first observed buyer: ₹4,919.91
- Customers and Economics / Platform contribution proxy: ₹-4,784,941.02

Action: Compare late delivery and return rates by region; assess marketing spend against first observed buyers.

## Project files

- [Excel workbook](08_Ecommerce_Operations_MIS.xlsx)
- [Source data and existing refresh utilities](data/)

## Verification scope

Supplied refresh script reran successfully; output matches supplied rollup. The original workbook and its dashboards were retained. This is a snapshot-based MIS, not native automatic Excel refresh. Identical raw/cleaned CSVs have been deduplicated. Existing refresh scripts are retained only to support the original workflow.

## Final formatting and refresh files

Cell fonts use Arial; larger dashboard KPI text is preserved for legibility. Freeze panes have been removed. Existing dashboard logic, charts and rollup values are unchanged. The existing Python refresh utility is provided separately in the optional refresh-tools archive, not in this portfolio folder. To use it, extract it back into this project’s `data/` folder. Without it, this is a snapshot and does not automatically rebuild the rollup from edited source tables. No fresh end-to-end Excel Desktop validation was performed.

## Dashboard screenshots

![Marketplace sales dashboard](./screenshots/marketplace-sales.png)

![Delivery and support dashboard](./screenshots/delivery-and-support.png)

These screenshots are from the supplied workbook and use synthetic data.

Excel desktop refresh and interactive functionality were not independently tested for this publication. The workbook and CSVs are supplied unchanged.
