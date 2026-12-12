# Kavach Components — Automotive component production

Synthetic Excel 365 portfolio project, FY2025. 35,555 combined source rows across 10 tables, 3 dashboards, 18 KPIs.

## Use
Open the XLSX and choose a region in B3 on each dashboard. Formulas update from the compact Monthly_Rollup sheet. All monetary amounts in INR.

## Refresh
Raw_Data and Cleaned_Data are identical because generation is clean; no fabricated cleaning steps. From `data/`, run `python refresh_rollup.py Cleaned_Data` after updating CSVs. Replace all 48 rows of Monthly_Rollup with the resulting CSV (keep header/order), and update raw workbook tables if needed. Excel source edits alone do not update the rollup.

## Business assumptions
Run-level sampled production reporting, not an exhaustive machine calendar; OEE uses planned minutes, actual running minutes and ideal cycle rates. Conversion cost excludes material and maintenance. Maintenance records are linked to runs.

No real people or companies. No native PivotTables, Power Query, Power Pivot or DAX; formula-driven reports and charts are the working alternative. Desktop Excel not tested.

## Business insights

All regions, FY2025. Synthetic observations, not real company results.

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
- Cost and Maintenance / Material cost: ₹90,293,986.89
- Cost and Maintenance / Conversion cost: ₹361,336,239.00
- Cost and Maintenance / Cost per good unit: ₹109.53
- Cost and Maintenance / Maintenance cost: ₹10,327,830.00
- Cost and Maintenance / Breakdown events: 1,306

Action: Investigate downtime and reject trends; prioritize low OEE plants and cost per unit.

## Project files

- [Excel workbook](07_Manufacturing_Production_MIS.xlsx)
- [Source data and existing refresh utilities](data/)

## Verification scope

Supplied refresh script reran successfully; output matches supplied rollup. The original workbook and its dashboards were retained. This is a snapshot-based MIS, not native automatic Excel refresh. Identical raw/cleaned CSVs have been deduplicated. Existing refresh scripts are retained only to support the original workflow.

## Final formatting and refresh files

Cell fonts use Arial; larger dashboard KPI text is preserved for legibility. Freeze panes have been removed. Existing dashboard logic, charts and rollup values are unchanged. The existing Python refresh utility is provided separately in the optional refresh-tools archive, not in this portfolio folder. To use it, extract it back into this project’s `data/` folder. Without it, this is a snapshot and does not automatically rebuild the rollup from edited source tables. No fresh end-to-end Excel Desktop validation was performed.

## Dashboard screenshots

![Plant operations dashboard](./screenshots/plant-operations.png)

![Quality and efficiency dashboard](./screenshots/quality-and-efficiency.png)

These screenshots are from the supplied workbook and use synthetic data.

Excel desktop refresh and interactive functionality were not independently tested for this publication. The workbook and CSVs are supplied unchanged.
