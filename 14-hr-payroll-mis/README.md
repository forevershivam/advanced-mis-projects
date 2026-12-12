# Pravah Business Services — Workforce & payroll operations

Synthetic Excel 365 portfolio project, FY2025. 31,003 combined source rows across 9 tables, 3 dashboards, 18 KPIs.

## Use
Open the XLSX and choose a region in B3 on each dashboard. Formulas update from the compact Monthly_Rollup sheet. All monetary amounts in INR.

## Refresh
Raw_Data and Cleaned_Data are identical because generation is clean; no fabricated cleaning steps. From `data/`, run `python refresh_rollup.py Cleaned_Data` after updating CSVs. Replace all 48 rows of Monthly_Rollup with the resulting CSV (keep header/order), and update raw workbook tables if needed. Excel source edits alone do not update the rollup.

## Business assumptions
Monthly payroll and attendance are one row per active employee-month. PF and tax are simplified training assumptions, not statutory calculations or tax advice. Active payroll includes employees who exit at month end.

No real people or companies. No native PivotTables, Power Query, Power Pivot or DAX; formula-driven reports and charts are the working alternative. Desktop Excel not tested.

## Business insights

All regions, FY2025. Synthetic observations, not real company results.

- Workforce / December active payroll headcount: 892
- Workforce / Average monthly headcount: 882.67
- Workforce / New hires: 160
- Workforce / Exits: 108
- Workforce / Annual attrition: 12.2%
- Workforce / Average rating: 3.03
- Payroll Control / Gross payroll: ₹750,241,054.68
- Payroll Control / Net salary paid: ₹655,480,582.09
- Payroll Control / Total deductions: ₹94,760,472.59
- Payroll Control / Employer cost: ₹809,963,571.92
- Payroll Control / Overtime pay: ₹28,593,959.38
- Payroll Control / Cost per employee-month: ₹76,469.37
- Attendance and Hiring / Scheduled workdays: 238,458
- Attendance and Hiring / Attendance rate: 93.7%
- Attendance and Hiring / Paid leave days: 13,094
- Attendance and Hiring / Unpaid absence rate: 0.8%
- Attendance and Hiring / Average time to fill: 27.14
- Attendance and Hiring / Cost per hire: ₹19,632.96

Action: compare attrition and absence by region; investigate overtime and recruiting costs.

## Project files

- [Excel workbook](04_HR_Payroll_MIS.xlsx)
- [Source data and existing refresh utilities](data/)

## Verification scope

Supplied refresh script reran successfully; output matches supplied rollup. The original workbook and its dashboards were retained. This is a snapshot-based MIS, not native automatic Excel refresh. Identical raw/cleaned CSVs have been deduplicated. Existing refresh scripts are retained only to support the original workflow.

## Final formatting and refresh files

Cell fonts use Arial; larger dashboard KPI text is preserved for legibility. Freeze panes have been removed. Existing dashboard logic, charts and rollup values are unchanged. The existing Python refresh utility is provided separately in the optional refresh-tools archive, not in this portfolio folder. To use it, extract it back into this project’s `data/` folder. Without it, this is a snapshot and does not automatically rebuild the rollup from edited source tables. No fresh end-to-end Excel Desktop validation was performed.

## Dashboard screenshots

![Workforce overview dashboard](./screenshots/workforce-overview.png)

![Payroll controls dashboard](./screenshots/payroll-controls.png)

These screenshots are from the supplied workbook and use synthetic data.

Excel desktop refresh and interactive functionality were not independently tested for this publication. The workbook and CSVs are supplied unchanged.
