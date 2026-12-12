# Triveni Connect — Telecom subscribers, billing and service operations

Synthetic Excel 365 portfolio project, FY2025. 35,760 combined source rows across 9 tables, 3 dashboards, 18 KPIs.

## Use
Open the XLSX and choose a region in B3 on each dashboard. Formulas update from the compact Monthly_Rollup sheet. All monetary amounts in INR.

## Refresh
Raw_Data and Cleaned_Data are identical because generation is clean; no fabricated cleaning steps. From `data/`, run `python refresh_rollup.py Cleaned_Data` after updating CSVs. Replace all 48 rows of Monthly_Rollup with the resulting CSV (keep header/order), and update raw workbook tables if needed. Excel source edits alone do not update the rollup.

## Business assumptions
Active billing subscriber includes exit month. Churn uses annual exits / average monthly billing subscribers, not monthly churn. Postpaid monthly plans and illustrative data overage at INR 5/GB; payments are recorded in bill month. Site availability is scheduled-minute weighted, not user-weighted.

No real people or companies. No native PivotTables, Power Query, Power Pivot or DAX; formula-driven reports and charts are the working alternative. Desktop Excel not tested.

## Business insights

All regions, FY2025. Synthetic observations, not real company results.

- Subscriber Performance / December active billing subscribers: 940
- Subscriber Performance / Average monthly billing subscribers: 902.08
- Subscriber Performance / New subscribers: 220
- Subscriber Performance / Churned subscribers: 110
- Subscriber Performance / Annual churn vs average base: 12.2%
- Subscriber Performance / ARPU per subscriber-month: ₹495.73
- Revenue and Collections / Billed revenue: ₹5,366,239.80
- Revenue and Collections / Base plan revenue: ₹5,173,375.00
- Revenue and Collections / Data overage revenue: ₹192,864.80
- Revenue and Collections / Payments received: ₹5,149,572.36
- Revenue and Collections / Collection efficiency: 96.0%
- Revenue and Collections / Unpaid billed amount: ₹216,667.44
- Service and Network / Data usage GB: 693,424.01
- Service and Network / Voice minutes: 11,249,020
- Service and Network / Support tickets: 1,415
- Service and Network / Resolution rate: 94.3%
- Service and Network / Mean resolution hours: 36.22
- Service and Network / Network availability: 99.8%

Action: Review unpaid bills and churn by region; prioritize service issues and site availability.

## Project files

- [Excel workbook](10_Telecom_Analytics_MIS.xlsx)
- [Source data and existing refresh utilities](data/)

## Verification scope

Supplied refresh script reran successfully; output matches supplied rollup. The original workbook and its dashboards were retained. This is a snapshot-based MIS, not native automatic Excel refresh. Identical raw/cleaned CSVs have been deduplicated. Existing refresh scripts are retained only to support the original workflow.

## Final formatting and refresh files

Cell fonts use Arial; larger dashboard KPI text is preserved for legibility. Freeze panes have been removed. Existing dashboard logic, charts and rollup values are unchanged. The existing Python refresh utility is provided separately in the optional refresh-tools archive, not in this portfolio folder. To use it, extract it back into this project’s `data/` folder. Without it, this is a snapshot and does not automatically rebuild the rollup from edited source tables. No fresh end-to-end Excel Desktop validation was performed.

## Dashboard screenshots

![Subscriber performance dashboard](./screenshots/subscriber-performance.png)

![Revenue and collections dashboard](./screenshots/revenue-and-collections.png)

These screenshots are from the supplied workbook and use synthetic data.

Excel desktop refresh and interactive functionality were not independently tested for this publication. The workbook and CSVs are supplied unchanged.
