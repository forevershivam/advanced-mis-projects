# Pravah Business Services — Workforce & payroll operations

This case study uses synthetic business data for FY2025. The 9 source tables contain 31,003 rows in total.

## Open the workbook

Open the workbook in Excel 365. Use the region selector in cell B3 on each of the three dashboards. Together they cover 18 KPIs. All monetary figures are in INR.

The dashboards read a prepared monthly rollup from the `Monthly_Rollup` sheet. The workbook and CSV files are snapshots; editing the CSVs or workbook source tabs does not rebuild the rollup.

I haven’t verified interactive behaviour in desktop Excel. These workbooks do not use native PivotTables, Power Query, Power Pivot or DAX.

## Business assumptions

Monthly payroll and attendance are one row per active employee-month. PF and tax are simplified training assumptions, not statutory calculations or tax advice. Active payroll includes employees who exit at month end.

## Business insights

All regions, FY2025. These figures are based on synthetic data.

- Workforce / December active payroll headcount: 892
- Workforce / Average monthly headcount: 882.67
- Workforce / New hires: 160
- Workforce / Exits: 108
- Workforce / Annual attrition: 12.2%
- Workforce / Average rating: 3.03
- Payroll Control / Gross payroll: ₹75,02,41,054.68
- Payroll Control / Net salary paid: ₹65,54,80,582.09
- Payroll Control / Total deductions: ₹9,47,60,472.59
- Payroll Control / Employer cost: ₹80,99,63,571.92
- Payroll Control / Overtime pay: ₹2,85,93,959.38
- Payroll Control / Cost per employee-month: ₹76,469.37
- Attendance and Hiring / Scheduled workdays: 238,458
- Attendance and Hiring / Attendance rate: 93.7%
- Attendance and Hiring / Paid leave days: 13,094
- Attendance and Hiring / Unpaid absence rate: 0.8%
- Attendance and Hiring / Average time to fill: 27.14
- Attendance and Hiring / Cost per hire: ₹19,632.96

What I’d check next: Compare attrition and absence by region; investigate overtime and recruiting costs.

## Project files

- [Excel workbook](04_HR_Payroll_MIS.xlsx)
- [Synthetic CSVs, data dictionary and KPI definitions](data/)

## Dashboard screenshots

![Workforce overview dashboard](./screenshots/workforce-overview.png)

![Payroll controls dashboard](./screenshots/payroll-controls.png)
