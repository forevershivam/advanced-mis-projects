# CartVed Marketplace — Marketplace fulfilment and customer operations

This case study uses synthetic business data for FY2025. The 11 source tables contain 39,991 rows in total.

## Open the workbook

Open the workbook in Excel 365. Use the region selector in cell B3 on each of the three dashboards. Together they cover 18 KPIs. All monetary figures are in INR.

The dashboards read a prepared monthly rollup from the `Monthly_Rollup` sheet. The workbook and CSV files are snapshots; editing the CSVs or workbook source tabs does not rebuild the rollup.

I haven’t verified interactive behaviour in desktop Excel. These workbooks do not use native PivotTables, Power Query, Power Pivot or DAX.

## Business assumptions

One SKU per order. GMV is transaction value, not platform revenue. Illustrative 12% commission on net GMV; platform contribution excludes other operating costs. First observed buyers are first fulfilled orders within dataset, not proven new lifetime customers. Reporting by order cohort.

## Business insights

All regions, FY2025. These figures are based on synthetic data.

- Marketplace Sales / Orders placed: 10,200
- Marketplace Sales / Fulfilled orders: 9,669
- Marketplace Sales / Cancellation rate: 5.2%
- Marketplace Sales / Fulfilled GMV after discounts: ₹7,26,84,554.30
- Marketplace Sales / Net GMV after refunds: ₹6,64,60,295.10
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
- Customers and Economics / Marketing spend: ₹1,16,01,149.00
- Customers and Economics / Spend per first observed buyer: ₹4,919.91
- Customers and Economics / Platform contribution proxy: -₹47,84,941.02

What I’d check next: Compare late delivery and return rates by region; assess marketing spend against first observed buyers.

## Project files

- [Excel workbook](08_Ecommerce_Operations_MIS.xlsx)
- [Synthetic CSVs, data dictionary and KPI definitions](data/)

## Dashboard screenshots

![Marketplace sales dashboard](./screenshots/marketplace-sales.png)

![Delivery and support dashboard](./screenshots/delivery-and-support.png)
