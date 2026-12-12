# Vistara Consumer Products — FMCG sales & distribution

This case study uses synthetic business data for FY2025. The 9 source tables contain 31,013 rows in total.

## Open the workbook

Open the workbook in Excel 365. Use the region selector in cell B3 on each of the three dashboards. Together they cover 18 KPIs. All monetary figures are in INR.

The dashboards read a prepared monthly rollup from the `Monthly_Rollup` sheet. The workbook and CSV files are snapshots; editing the CSVs or workbook source tabs does not rebuild the rollup.

I haven’t verified interactive behaviour in desktop Excel. These workbooks do not use native PivotTables, Power Query, Power Pivot or DAX.

## Business assumptions

2025 invoice cohort; receipts are counted only through 31 Dec 2025. Tax excluded. Targets are independently simulated. Returns are credited in invoice month. Late receipts use distributor credit terms.

## Business insights

All regions, FY2025. These figures are based on synthetic data.

- Executive Sales / Net revenue: ₹12,96,43,204.92
- Executive Sales / Gross revenue: ₹13,79,68,095.00
- Executive Sales / Gross profit: ₹3,86,63,779.19
- Executive Sales / Gross margin: 29.8%
- Executive Sales / Target attainment: 119.8%
- Executive Sales / Invoice count: 14,400
- Distribution / Units shipped: 294,550
- Distribution / Units returned: 3,256
- Distribution / Net units: 291,294
- Distribution / Return rate (units): 1.1%
- Distribution / Discount rate: 5.0%
- Distribution / Net value per invoice: ₹9,003.00
- Collections / Cash collected: ₹10,36,86,558.81
- Collections / Outstanding at year end: ₹2,59,56,646.11
- Collections / Collection efficiency: 80.0%
- Collections / Fully settled invoices: 10,386
- Collections / Settlement rate: 72.1%
- Collections / Late receipts: 6,687

What I’d check next: Review regions missing sales targets and collect unpaid invoice balances; analyse return reasons and distributor terms.

## Project files

- [Excel workbook](02_Sales_Distribution_MIS.xlsx)
- [Synthetic CSVs, data dictionary and KPI definitions](data/)

## Dashboard screenshots

![Executive sales dashboard](./screenshots/executive-sales.png)

![Distribution and returns dashboard](./screenshots/distribution-and-returns.png)
