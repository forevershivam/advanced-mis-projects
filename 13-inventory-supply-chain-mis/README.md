# Nexora Electronics — Electronics inventory & procurement

Synthetic Excel 365 portfolio project, FY2025. 30,255 combined source rows across 10 tables, 3 dashboards, 18 KPIs.

## Use
Open the XLSX and choose a region in B3 on each dashboard. Formulas update from the compact Monthly_Rollup sheet. All monetary amounts in INR.

## Refresh
Raw_Data and Cleaned_Data are identical because generation is clean; no fabricated cleaning steps. From `data/`, run `python refresh_rollup.py Cleaned_Data` after updating CSVs. Replace all 48 rows of Monthly_Rollup with the resulting CSV (keep header/order), and update raw workbook tables if needed. Excel source edits alone do not update the rollup.

## Business assumptions
Stock uses a constant SKU cost, with receipts posted before end-of-month sales and damages. Book inventory excludes the unposted December physical count variance. Store/SKU month-end snapshot counts are not additive over months.

No real people or companies. No native PivotTables, Power Query, Power Pivot or DAX; formula-driven reports and charts are the working alternative. Desktop Excel not tested.

## Business insights

All regions, FY2025. Synthetic observations, not real company results.

- Inventory Control / December closing book value: ₹1,488,680,550.00
- Inventory Control / Average month-end inventory: ₹1,195,323,141.67
- Inventory Control / Inventory turnover: 0.73
- Inventory Control / December stockout SKUs: 302
- Inventory Control / December below reorder: 383
- Inventory Control / December physical value: ₹1,483,847,900.00
- Procurement / Purchase orders: 7,200
- Procurement / Units ordered: 68,157
- Procurement / Units received: 67,248
- Procurement / Fill rate: 98.7%
- Procurement / On-time receipt rate: 50.8%
- Procurement / Purchase receipt cost: ₹1,514,807,150.00
- Sales and Audit / Sales revenue: ₹1,043,814,540.00
- Sales and Audit / Gross profit: ₹173,969,090.00
- Sales and Audit / Gross margin: 16.7%
- Sales and Audit / Damage cost: ₹30,315,700.00
- Sales and Audit / Audit accuracy: 93.7%
- Sales and Audit / Audit shortage cost: ₹4,832,650.00

Action: prioritize below-reorder SKUs, reconcile physical shortages and follow up late supplier receipts.

## Project files

- [Excel workbook](03_Inventory_Supply_Chain_MIS.xlsx)
- [Source data and existing refresh utilities](data/)

## Verification scope

Supplied refresh script reran successfully; output matches supplied rollup. The original workbook and its dashboards were retained. This is a snapshot-based MIS, not native automatic Excel refresh. Identical raw/cleaned CSVs have been deduplicated. Existing refresh scripts are retained only to support the original workflow.

## Final formatting and refresh files

Cell fonts use Arial; larger dashboard KPI text is preserved for legibility. Freeze panes have been removed. Existing dashboard logic, charts and rollup values are unchanged. The existing Python refresh utility is provided separately in the optional refresh-tools archive, not in this portfolio folder. To use it, extract it back into this project’s `data/` folder. Without it, this is a snapshot and does not automatically rebuild the rollup from edited source tables. No fresh end-to-end Excel Desktop validation was performed.

## Dashboard screenshots

![Inventory control dashboard](./screenshots/inventory-control.png)

![Procurement dashboard](./screenshots/procurement.png)

These screenshots are from the supplied workbook and use synthetic data.

Excel desktop refresh and interactive functionality were not independently tested for this publication. The workbook and CSVs are supplied unchanged.
