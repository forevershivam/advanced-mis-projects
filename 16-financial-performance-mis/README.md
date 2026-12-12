# Aarvika Industrial Services — Corporate finance and FP&A

This case study uses synthetic business data for FY2025. The 9 source tables contain 26,331 rows in total.

## Open the workbook

Open the workbook in Excel 365. Use the region selector in cell B3 on each of the three dashboards. Together they cover 18 KPIs. All monetary figures are in INR.

The dashboards read a prepared monthly rollup from the `Monthly_Rollup` sheet. The workbook and CSV files are snapshots; editing the CSVs or workbook source tabs does not rebuild the rollup.

I haven’t verified interactive behaviour in desktop Excel. These workbooks do not use native PivotTables, Power Query, Power Pivot or DAX.

## Business assumptions

Accrual revenue and expenses from invoice journal register, settlement cash on actual dates, opening cash only, no opening AR/AP, straight-line depreciation from acquisition month; tax, financing and statutory accounts excluded. Cost variance positive = favourable. Journal register is not a full double-entry general ledger.

## Business insights

All regions, FY2025. These figures are based on synthetic data.

- CFO Performance / Revenue: ₹18,27,48,088.34
- CFO Performance / Gross profit: ₹14,09,55,096.79
- CFO Performance / Gross margin: 77.1%
- CFO Performance / EBITDA: ₹3,85,55,043.20
- CFO Performance / EBITDA margin: 21.1%
- CFO Performance / Operating profit (EBIT): ₹3,58,66,276.38
- Budget Control / Budget revenue: ₹18,16,65,147.00
- Budget Control / Revenue variance: ₹10,82,941.34
- Budget Control / Revenue attainment: 100.6%
- Budget Control / Operating cost: ₹14,41,93,045.14
- Budget Control / Cost budget variance: -₹7,63,552.14
- Budget Control / Opex utilisation: 100.5%
- Cash and Working Capital / Customer receipts: ₹16,35,68,049.90
- Cash and Working Capital / Vendor payments: ₹12,74,55,593.41
- Cash and Working Capital / Capex: ₹2,52,81,000.00
- Cash and Working Capital / Closing cash: ₹4,28,31,456.49
- Cash and Working Capital / Closing receivables: ₹1,91,80,038.44
- Cash and Working Capital / Closing payables: ₹1,67,37,451.73

What I’d check next: Review unfavourable cost variances and outstanding receivables; plan liquidity around capex.

## Project files

- [Excel workbook](06_Financial_Performance_MIS.xlsx)
- [Synthetic CSVs, data dictionary and KPI definitions](data/)

## Dashboard screenshots

![Financial performance dashboard](./screenshots/financial-performance.png)

![Budget control dashboard](./screenshots/budget-control.png)
