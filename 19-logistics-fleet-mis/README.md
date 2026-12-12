# Setu Freight Solutions — Road freight and fleet operations

This case study uses synthetic business data for FY2025. The 10 source tables contain 31,648 rows in total.

## Open the workbook

Open the workbook in Excel 365. Use the region selector in cell B3 on each of the three dashboards. Together they cover 18 KPIs. All monetary figures are in INR.

The dashboards read a prepared monthly rollup from the `Monthly_Rollup` sheet. The workbook and CSV files are snapshots; editing the CSVs or workbook source tabs does not rebuild the rollup.

I haven’t verified interactive behaviour in desktop Excel. These workbooks do not use native PivotTables, Power Query, Power Pivot or DAX.

## Business assumptions

Trip-level sample, not a full vehicle dispatch calendar. Direct contribution excludes depreciation, insurance and corporate overhead. Load utilisation is tonnes moved divided by summed trip capacity. Delivery SLA measured by promised versus actual days.

## Business insights

All regions, FY2025. These figures are based on synthetic data.

- Fleet Performance / Trips: 7,200
- Fleet Performance / Total kilometres: 3,802,821
- Fleet Performance / Loaded kilometres: 3,222,473
- Fleet Performance / Empty kilometre rate: 15.3%
- Fleet Performance / Load utilisation: 68.0%
- Fleet Performance / Fuel efficiency km per litre: 5.78
- Delivery SLA / Shipments: 14,400
- Delivery SLA / Tonnes moved: 41,817.78
- Delivery SLA / On-time delivery: 50.1%
- Delivery SLA / Late shipments: 7,182
- Delivery SLA / Average delivery days: 2.50
- Delivery SLA / Shipments per trip: 2.00
- Transport Economics / Freight revenue: ₹10,15,80,877.12
- Transport Economics / Fuel cost: ₹6,19,28,753.40
- Transport Economics / Direct trip cost: ₹8,53,81,706.40
- Transport Economics / Cost per kilometre: ₹22.45
- Transport Economics / Direct contribution: ₹1,61,99,170.72
- Transport Economics / Maintenance downtime hours: 6,917

What I’d check next: Review empty kilometres and low load utilisation; improve route economics and maintenance planning.

## Project files

- [Excel workbook](09_Logistics_Fleet_MIS.xlsx)
- [Synthetic CSVs, data dictionary and KPI definitions](data/)

## Dashboard screenshots

![Fleet performance dashboard](./screenshots/fleet-performance.png)

![Delivery service levels dashboard](./screenshots/delivery-service-levels.png)
