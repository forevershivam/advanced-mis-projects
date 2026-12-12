# Saarthi Retail Bank — Retail lending & collections

Synthetic Excel 365 portfolio project, FY2025. 39,492 combined source rows across 8 tables, 3 dashboards, 18 KPIs.

## Use
Open the XLSX and choose a region in B3 on each dashboard. Formulas update from the compact Monthly_Rollup sheet. All monetary amounts in INR.

## Refresh
Raw_Data and Cleaned_Data are identical because generation is clean; no fabricated cleaning steps. From `data/`, run `python refresh_rollup.py Cleaned_Data` after updating CSVs. Replace all 48 rows of Monthly_Rollup with the resulting CSV (keep header/order), and update raw workbook tables if needed. Excel source edits alone do not update the rollup.

## Business assumptions
Simplified equal-principal declining-balance amortization; interest-first payment allocation against individual dues. Prior-year loans are treated as opening balances with no pre-2025 instalments due. DPD = calendar days since oldest partly/unpaid due. 90+ DPD is an illustrative risk flag, not a regulatory NPA classification.

No real people or companies. No native PivotTables, Power Query, Power Pivot or DAX; formula-driven reports and charts are the working alternative. Desktop Excel not tested.

## Business insights

All regions, FY2025. Synthetic observations, not real company results.

- Lending / Applications in 2025: 1,200
- Lending / Approvals in 2025: 600
- Lending / Approval rate: 50.0%
- Lending / New loans: 600
- Lending / Disbursements: ₹444,640,000.00
- Lending / Average disbursement: ₹741,066.67
- Collections / Scheduled dues: ₹372,981,741.17
- Collections / Total collections: ₹351,537,917.52
- Collections / Collection ratio: 94.3%
- Collections / Principal collected: ₹239,026,599.92
- Collections / Interest collected: ₹112,511,317.60
- Collections / December arrears: ₹21,443,823.65
- Portfolio Risk / December outstanding principal: ₹1,046,753,400.08
- Portfolio Risk / December active loans: 1,700
- Portfolio Risk / December overdue loans: 675
- Portfolio Risk / December 90+ DPD loans: 533
- Portfolio Risk / December 90+ DPD exposure: ₹337,399,301.58
- Portfolio Risk / 90+ DPD exposure ratio: 32.2%

Action: prioritize accounts with 90+ DPD and arrears, monitor collections against scheduled dues; do not treat the illustrative flag as regulatory NPA.

## Project files

- [Excel workbook](05_Banking_Loan_Portfolio_MIS.xlsx)
- [Source data and existing refresh utilities](data/)

## Verification scope

Supplied refresh script reran successfully; output matches supplied rollup. The original workbook and its dashboards were retained. This is a snapshot-based MIS, not native automatic Excel refresh. Identical raw/cleaned CSVs have been deduplicated. Existing refresh scripts are retained only to support the original workflow.

## Final formatting and refresh files

Cell fonts use Arial; larger dashboard KPI text is preserved for legibility. Freeze panes have been removed. Existing dashboard logic, charts and rollup values are unchanged. The existing Python refresh utility is provided separately in the optional refresh-tools archive, not in this portfolio folder. To use it, extract it back into this project’s `data/` folder. Without it, this is a snapshot and does not automatically rebuild the rollup from edited source tables. No fresh end-to-end Excel Desktop validation was performed.

## Dashboard screenshots

![Lending overview dashboard](./screenshots/lending-overview.png)

![Collections dashboard](./screenshots/collections.png)

These screenshots are from the supplied workbook and use synthetic data.

Excel desktop refresh and interactive functionality were not independently tested for this publication. The workbook and CSVs are supplied unchanged.
