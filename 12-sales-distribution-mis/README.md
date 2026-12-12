# Vistara Consumer Products — FMCG sales & distribution

Synthetic Excel 365 portfolio project, FY2025. 31,013 combined source rows across 9 tables, 3 dashboards, 18 KPIs.

## Use
Open the XLSX and choose a region in B3 on each dashboard. Formulas update from the compact Monthly_Rollup sheet. All monetary amounts in INR.

## Refresh
Raw_Data and Cleaned_Data are identical because generation is clean; no fabricated cleaning steps. From `data/`, run `python refresh_rollup.py Cleaned_Data` after updating CSVs. Replace all 48 rows of Monthly_Rollup with the resulting CSV (keep header/order), and update raw workbook tables if needed. Excel source edits alone do not update the rollup.

## Business assumptions
2025 invoice cohort; receipts are counted only through 31 Dec 2025. Tax excluded. Targets are independently simulated. Returns are credited in invoice month. Late receipts use distributor credit terms.

No real people or companies. No native PivotTables, Power Query, Power Pivot or DAX; formula-driven reports and charts are the working alternative. Desktop Excel not tested.

## Business insights

All regions, FY2025. Synthetic observations, not real company results.

- Executive Sales / Net revenue: ₹129,643,204.92
- Executive Sales / Gross revenue: ₹137,968,095.00
- Executive Sales / Gross profit: ₹38,663,779.19
- Executive Sales / Gross margin: 29.8%
- Executive Sales / Target attainment: 119.8%
- Executive Sales / Invoice count: 14,400
- Distribution / Units shipped: 294,550
- Distribution / Units returned: 3,256
- Distribution / Net units: 291,294
- Distribution / Return rate (units): 1.1%
- Distribution / Discount rate: 5.0%
- Distribution / Net value per invoice: ₹9,003.00
- Collections / Cash collected: ₹103,686,558.81
- Collections / Outstanding at year end: ₹25,956,646.11
- Collections / Collection efficiency: 80.0%
- Collections / Fully settled invoices: 10,386
- Collections / Settlement rate: 72.1%
- Collections / Late receipts: 6,687

Action: review regions missing sales targets and collect unpaid invoice balances; analyse return reasons and distributor terms.

## Project files

- [Excel workbook](02_Sales_Distribution_MIS.xlsx)
- [Source data and existing refresh utilities](data/)

## Verification scope

Supplied refresh script reran successfully; output matches supplied rollup. The original workbook and its dashboards were retained. This is a snapshot-based MIS, not native automatic Excel refresh. Identical raw/cleaned CSVs have been deduplicated. Existing refresh scripts are retained only to support the original workflow.

## Final formatting and refresh files

Cell fonts use Arial; larger dashboard KPI text is preserved for legibility. Freeze panes have been removed. Existing dashboard logic, charts and rollup values are unchanged. The existing Python refresh utility is provided separately in the optional refresh-tools archive, not in this portfolio folder. To use it, extract it back into this project’s `data/` folder. Without it, this is a snapshot and does not automatically rebuild the rollup from edited source tables. No fresh end-to-end Excel Desktop validation was performed.

## Dashboard screenshots

![Executive sales dashboard](./screenshots/executive-sales.png)

![Distribution and returns dashboard](./screenshots/distribution-and-returns.png)

These screenshots are from the supplied workbook and use synthetic data.

Excel desktop refresh and interactive functionality were not independently tested for this publication. The workbook and CSVs are supplied unchanged.
