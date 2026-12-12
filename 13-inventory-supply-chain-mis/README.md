# Nexora Electronics — Electronics inventory & procurement

This case study uses synthetic business data for FY2025. The 10 source tables contain 30,255 rows in total.

## Open the workbook

Open the workbook in Excel 365. Use the region selector in cell B3 on each of the three dashboards. Together they cover 18 KPIs. All monetary figures are in INR.

The dashboards read a prepared monthly rollup from the `Monthly_Rollup` sheet. The workbook and CSV files are snapshots; editing the CSVs or workbook source tabs does not rebuild the rollup.

I haven’t verified interactive behaviour in desktop Excel. These workbooks do not use native PivotTables, Power Query, Power Pivot or DAX.

## Business assumptions

Stock uses a constant SKU cost, with receipts posted before end-of-month sales and damages. Book inventory excludes the unposted December physical count variance. Store/SKU month-end snapshot counts are not additive over months.

## Business insights

All regions, FY2025. These figures are based on synthetic data.

- Inventory Control / December closing book value: ₹1,48,86,80,550.00
- Inventory Control / Average month-end inventory: ₹1,19,53,23,141.67
- Inventory Control / Inventory turnover: 0.73
- Inventory Control / December stockout SKUs: 302
- Inventory Control / December below reorder: 383
- Inventory Control / December physical value: ₹1,48,38,47,900.00
- Procurement / Purchase orders: 7,200
- Procurement / Units ordered: 68,157
- Procurement / Units received: 67,248
- Procurement / Fill rate: 98.7%
- Procurement / On-time receipt rate: 50.8%
- Procurement / Purchase receipt cost: ₹1,51,48,07,150.00
- Sales and Audit / Sales revenue: ₹1,04,38,14,540.00
- Sales and Audit / Gross profit: ₹17,39,69,090.00
- Sales and Audit / Gross margin: 16.7%
- Sales and Audit / Damage cost: ₹3,03,15,700.00
- Sales and Audit / Audit accuracy: 93.7%
- Sales and Audit / Audit shortage cost: ₹48,32,650.00

What I’d check next: Prioritize below-reorder SKUs, reconcile physical shortages and follow up late supplier receipts.

## Project files

- [Excel workbook](03_Inventory_Supply_Chain_MIS.xlsx)
- [Synthetic CSVs, data dictionary and KPI definitions](data/)

## Dashboard screenshots

![Inventory control dashboard](./screenshots/inventory-control.png)

![Procurement dashboard](./screenshots/procurement.png)
