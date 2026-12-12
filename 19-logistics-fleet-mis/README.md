# Setu Freight Solutions — Road freight and fleet operations

Synthetic Excel 365 portfolio project, FY2025. 31,648 combined source rows across 10 tables, 3 dashboards, 18 KPIs.

## Use
Open the XLSX and choose a region in B3 on each dashboard. Formulas update from the compact Monthly_Rollup sheet. All monetary amounts in INR.

## Refresh
Raw_Data and Cleaned_Data are identical because generation is clean; no fabricated cleaning steps. From `data/`, run `python refresh_rollup.py Cleaned_Data` after updating CSVs. Replace all 48 rows of Monthly_Rollup with the resulting CSV (keep header/order), and update raw workbook tables if needed. Excel source edits alone do not update the rollup.

## Business assumptions
Trip-level sample, not a full vehicle dispatch calendar. Direct contribution excludes depreciation, insurance and corporate overhead. Load utilisation is tonnes moved divided by summed trip capacity. Delivery SLA measured by promised versus actual days.

No real people or companies. No native PivotTables, Power Query, Power Pivot or DAX; formula-driven reports and charts are the working alternative. Desktop Excel not tested.

## Business insights

All regions, FY2025. Synthetic observations, not real company results.

- Fleet Performance / Trips: 7,200
- Fleet Performance / Total kilometres: 3,802,821
- Fleet Performance / Loaded kilometres: 3,222,473
- Fleet Performance / Empty kilometre rate: 15.3%
- Fleet Performance / Load utilisation: 68.0%
- Fleet Performance / Fuel efficiency km per litre: 5.78
- Delivery SLA / Shipments: 14,400
- Delivery SLA / Tonnes moved: 41,817.78
- Delivery SLA / On-time delivery: 50.1%
- Delivery SLA / Late shipments: 7,182
- Delivery SLA / Average delivery days: 2.50
- Delivery SLA / Shipments per trip: 2.00
- Transport Economics / Freight revenue: ₹101,580,877.12
- Transport Economics / Fuel cost: ₹61,928,753.40
- Transport Economics / Direct trip cost: ₹85,381,706.40
- Transport Economics / Cost per kilometre: ₹22.45
- Transport Economics / Direct contribution: ₹16,199,170.72
- Transport Economics / Maintenance downtime hours: 6,917

Action: Review empty kilometres and low load utilisation; improve route economics and maintenance planning.

## Project files

- [Excel workbook](09_Logistics_Fleet_MIS.xlsx)
- [Source data and existing refresh utilities](data/)

## Verification scope

Supplied refresh script reran successfully; output matches supplied rollup. The original workbook and its dashboards were retained. This is a snapshot-based MIS, not native automatic Excel refresh. Identical raw/cleaned CSVs have been deduplicated. Existing refresh scripts are retained only to support the original workflow.

## Final formatting and refresh files

Cell fonts use Arial; larger dashboard KPI text is preserved for legibility. Freeze panes have been removed. Existing dashboard logic, charts and rollup values are unchanged. The existing Python refresh utility is provided separately in the optional refresh-tools archive, not in this portfolio folder. To use it, extract it back into this project’s `data/` folder. Without it, this is a snapshot and does not automatically rebuild the rollup from edited source tables. No fresh end-to-end Excel Desktop validation was performed.

## Dashboard screenshots

![Fleet performance dashboard](./screenshots/fleet-performance.png)

![Delivery service levels dashboard](./screenshots/delivery-service-levels.png)

These screenshots are from the supplied workbook and use synthetic data.

Excel desktop refresh and interactive functionality were not independently tested for this publication. The workbook and CSVs are supplied unchanged.
