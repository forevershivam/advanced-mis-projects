# Aarvika Industrial Services — Corporate finance and FP&A

Synthetic Excel 365 portfolio project, FY2025. 26,331 combined source rows across 9 tables, 3 dashboards, 18 KPIs.

## Use
Open the XLSX and choose a region in B3 on each dashboard. Formulas update from the compact Monthly_Rollup sheet. All monetary amounts in INR.

## Refresh
Raw_Data and Cleaned_Data are identical because generation is clean; no fabricated cleaning steps. From `data/`, run `python refresh_rollup.py Cleaned_Data` after updating CSVs. Replace all 48 rows of Monthly_Rollup with the resulting CSV (keep header/order), and update raw workbook tables if needed. Excel source edits alone do not update the rollup.

## Business assumptions
Accrual revenue and expenses from invoice journal register, settlement cash on actual dates, opening cash only, no opening AR/AP, straight-line depreciation from acquisition month; tax, financing and statutory accounts excluded. Cost variance positive = favourable. Journal register is not a full double-entry general ledger.

No real people or companies. No native PivotTables, Power Query, Power Pivot or DAX; formula-driven reports and charts are the working alternative. Desktop Excel not tested.

## Business insights

All regions, FY2025. Synthetic observations, not real company results.

- CFO Performance / Revenue: ₹182,748,088.34
- CFO Performance / Gross profit: ₹140,955,096.79
- CFO Performance / Gross margin: 77.1%
- CFO Performance / EBITDA: ₹38,555,043.20
- CFO Performance / EBITDA margin: 21.1%
- CFO Performance / Operating profit (EBIT): ₹35,866,276.38
- Budget Control / Budget revenue: ₹181,665,147.00
- Budget Control / Revenue variance: ₹1,082,941.34
- Budget Control / Revenue attainment: 100.6%
- Budget Control / Operating cost: ₹144,193,045.14
- Budget Control / Cost budget variance: ₹-763,552.14
- Budget Control / Opex utilisation: 100.5%
- Cash and Working Capital / Customer receipts: ₹163,568,049.90
- Cash and Working Capital / Vendor payments: ₹127,455,593.41
- Cash and Working Capital / Capex: ₹25,281,000.00
- Cash and Working Capital / Closing cash: ₹42,831,456.49
- Cash and Working Capital / Closing receivables: ₹19,180,038.44
- Cash and Working Capital / Closing payables: ₹16,737,451.73

Action: Review unfavourable cost variances and outstanding receivables; plan liquidity around capex.

## Project files

- [Excel workbook](06_Financial_Performance_MIS.xlsx)
- [Source data and existing refresh utilities](data/)

## Verification scope

Supplied refresh script reran successfully; output matches supplied rollup. The original workbook and its dashboards were retained. This is a snapshot-based MIS, not native automatic Excel refresh. Identical raw/cleaned CSVs have been deduplicated. Existing refresh scripts are retained only to support the original workflow.

## Final formatting and refresh files

Cell fonts use Arial; larger dashboard KPI text is preserved for legibility. Freeze panes have been removed. Existing dashboard logic, charts and rollup values are unchanged. The existing Python refresh utility is provided separately in the optional refresh-tools archive, not in this portfolio folder. To use it, extract it back into this project’s `data/` folder. Without it, this is a snapshot and does not automatically rebuild the rollup from edited source tables. No fresh end-to-end Excel Desktop validation was performed.

## Dashboard screenshots

![Financial performance dashboard](./screenshots/financial-performance.png)

![Budget control dashboard](./screenshots/budget-control.png)

These screenshots are from the supplied workbook and use synthetic data.

Excel desktop refresh and interactive functionality were not independently tested for this publication. The workbook and CSVs are supplied unchanged.
