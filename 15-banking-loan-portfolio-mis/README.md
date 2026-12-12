# Saarthi Retail Bank — Retail lending & collections

This case study uses synthetic business data for FY2025. The 8 source tables contain 39,492 rows in total.

## Open the workbook

Open the workbook in Excel 365. Use the region selector in cell B3 on each of the three dashboards. Together they cover 18 KPIs. All monetary figures are in INR.

The dashboards read a prepared monthly rollup from the `Monthly_Rollup` sheet. The workbook and CSV files are snapshots; editing the CSVs or workbook source tabs does not rebuild the rollup.

I haven’t verified interactive behaviour in desktop Excel. These workbooks do not use native PivotTables, Power Query, Power Pivot or DAX.

## Business assumptions

Simplified equal-principal declining-balance amortization; interest-first payment allocation against individual dues. Prior-year loans are treated as opening balances with no pre-2025 instalments due. DPD = calendar days since oldest partly/unpaid due. 90+ DPD is an illustrative risk flag, not a regulatory NPA classification.

## Business insights

All regions, FY2025. These figures are based on synthetic data.

- Lending / Applications in 2025: 1,200
- Lending / Approvals in 2025: 600
- Lending / Approval rate: 50.0%
- Lending / New loans: 600
- Lending / Disbursements: ₹44,46,40,000.00
- Lending / Average disbursement: ₹7,41,066.67
- Collections / Scheduled dues: ₹37,29,81,741.17
- Collections / Total collections: ₹35,15,37,917.52
- Collections / Collection ratio: 94.3%
- Collections / Principal collected: ₹23,90,26,599.92
- Collections / Interest collected: ₹11,25,11,317.60
- Collections / December arrears: ₹2,14,43,823.65
- Portfolio Risk / December outstanding principal: ₹1,04,67,53,400.08
- Portfolio Risk / December active loans: 1,700
- Portfolio Risk / December overdue loans: 675
- Portfolio Risk / December 90+ DPD loans: 533
- Portfolio Risk / December 90+ DPD exposure: ₹33,73,99,301.58
- Portfolio Risk / 90+ DPD exposure ratio: 32.2%

What I’d check next: Prioritize accounts with 90+ DPD and arrears, monitor collections against scheduled dues; do not treat the illustrative flag as regulatory NPA.

## Project files

- [Excel workbook](05_Banking_Loan_Portfolio_MIS.xlsx)
- [Synthetic CSVs, data dictionary and KPI definitions](data/)

## Dashboard screenshots

![Lending overview dashboard](./screenshots/lending-overview.png)

![Collections dashboard](./screenshots/collections.png)
