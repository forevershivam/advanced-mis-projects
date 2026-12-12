# Kavach Components — Automotive component production

This case study uses synthetic business data for FY2025. The 10 source tables contain 35,555 rows in total.

## Open the workbook

Open the workbook in Excel 365. Use the region selector in cell B3 on each of the three dashboards. Together they cover 18 KPIs. All monetary figures are in INR.

The dashboards read a prepared monthly rollup from the `Monthly_Rollup` sheet. The workbook and CSV files are snapshots; editing the CSVs or workbook source tabs does not rebuild the rollup.

I haven’t verified interactive behaviour in desktop Excel. These workbooks do not use native PivotTables, Power Query, Power Pivot or DAX.

## Business assumptions

Run-level sampled production reporting, not an exhaustive machine calendar; OEE uses planned minutes, actual running minutes and ideal cycle rates. Conversion cost excludes material and maintenance. Maintenance records are linked to runs.

## Business insights

All regions, FY2025. These figures are based on synthetic data.

- Plant Operations / Production runs: 7,200
- Plant Operations / Target units: 5,292,576
- Plant Operations / Output units: 4,225,677
- Plant Operations / Good units: 4,123,501
- Plant Operations / Target attainment: 79.8%
- Plant Operations / OEE: 77.9%
- Quality and Efficiency / Availability: 92.3%
- Quality and Efficiency / Performance: 86.5%
- Quality and Efficiency / Quality yield: 97.6%
- Quality and Efficiency / Rejected units: 102,176
- Quality and Efficiency / Reject rate: 2.4%
- Quality and Efficiency / Downtime hours: 4,430.50
- Cost and Maintenance / Material consumed kg: 3,798,231.93
- Cost and Maintenance / Material cost: ₹9,02,93,986.89
- Cost and Maintenance / Conversion cost: ₹36,13,36,239.00
- Cost and Maintenance / Cost per good unit: ₹109.53
- Cost and Maintenance / Maintenance cost: ₹1,03,27,830.00
- Cost and Maintenance / Breakdown events: 1,306

What I’d check next: Investigate downtime and reject trends; prioritize low OEE plants and cost per unit.

## Project files

- [Excel workbook](07_Manufacturing_Production_MIS.xlsx)
- [Synthetic CSVs, data dictionary and KPI definitions](data/)

## Dashboard screenshots

![Plant operations dashboard](./screenshots/plant-operations.png)

![Quality and efficiency dashboard](./screenshots/quality-and-efficiency.png)
