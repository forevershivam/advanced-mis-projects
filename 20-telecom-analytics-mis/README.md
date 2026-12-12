# Triveni Connect — Telecom subscribers, billing and service operations

This case study uses synthetic business data for FY2025. The 9 source tables contain 35,760 rows in total.

## Open the workbook

Open the workbook in Excel 365. Use the region selector in cell B3 on each of the three dashboards. Together they cover 18 KPIs. All monetary figures are in INR.

The dashboards read a prepared monthly rollup from the `Monthly_Rollup` sheet. The workbook and CSV files are snapshots; editing the CSVs or workbook source tabs does not rebuild the rollup.

I haven’t verified interactive behaviour in desktop Excel. These workbooks do not use native PivotTables, Power Query, Power Pivot or DAX.

## Business assumptions

Active billing subscriber includes exit month. Churn uses annual exits / average monthly billing subscribers, not monthly churn. Postpaid monthly plans and illustrative data overage at ₹5/GB; payments are recorded in bill month. Site availability is scheduled-minute weighted, not user-weighted.

## Business insights

All regions, FY2025. These figures are based on synthetic data.

- Subscriber Performance / December active billing subscribers: 940
- Subscriber Performance / Average monthly billing subscribers: 902.08
- Subscriber Performance / New subscribers: 220
- Subscriber Performance / Churned subscribers: 110
- Subscriber Performance / Annual churn vs average base: 12.2%
- Subscriber Performance / ARPU per subscriber-month: ₹495.73
- Revenue and Collections / Billed revenue: ₹53,66,239.80
- Revenue and Collections / Base plan revenue: ₹51,73,375.00
- Revenue and Collections / Data overage revenue: ₹1,92,864.80
- Revenue and Collections / Payments received: ₹51,49,572.36
- Revenue and Collections / Collection efficiency: 96.0%
- Revenue and Collections / Unpaid billed amount: ₹2,16,667.44
- Service and Network / Data usage GB: 693,424.01
- Service and Network / Voice minutes: 11,249,020
- Service and Network / Support tickets: 1,415
- Service and Network / Resolution rate: 94.3%
- Service and Network / Mean resolution hours: 36.22
- Service and Network / Network availability: 99.8%

What I’d check next: Review unpaid bills and churn by region; prioritize service issues and site availability.

## Project files

- [Excel workbook](10_Telecom_Analytics_MIS.xlsx)
- [Synthetic CSVs, data dictionary and KPI definitions](data/)

## Dashboard screenshots

![Subscriber performance dashboard](./screenshots/subscriber-performance.png)

![Revenue and collections dashboard](./screenshots/revenue-and-collections.png)
