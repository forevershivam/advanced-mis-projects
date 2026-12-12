# Advanced MIS Projects

Ten Excel case studies using synthetic data. Each project has a workbook, a guide and CSV exports, with **124 CSV files** across the collection. The CSV count includes data dictionaries, KPI definitions and rollups as well as input tables. It is not a count of independent datasets.

## Project index and Excel techniques

| No. | Project | CSV files | Example inputs | What the formulas do |
|---|---|---:|---|---|
| 11 | [Aarohan Health — Hospital Management MIS](./11-hospital-management-mis/)  12 | Encounters, bed activity, bills, claims | Uses `SUMIF` for monthly totals and `SUMIFS` for month-and-region totals on the Executive sheet. |
| 12 | [Vistara Consumer Products — FMCG sales & distribution](./12-sales-distribution-mis/)  12 | Invoices, receipts, returns, outlet targets | Uses `IF` to switch between all regions and a selected region; `SUMIFS` totals the selected month and region. |
| 13 | [Nexora Electronics — Electronics inventory & procurement](./13-inventory-supply-chain-mis/)  13 | Opening stock, purchase orders, receipts, sales and audits | Uses `SUMIF` / `SUMIFS` to feed the Inventory Control trends from monthly rollups. |
| 14 | [Pravah Business Services — Workforce & payroll operations](./14-hr-payroll-mis/)  12 | Employees, attendance, payroll and leave | Uses `SUMIFS` for month-and-region figures on Workforce; `IFERROR` handles undefined dashboard metrics. |
| 15 | [Saarthi Retail Bank — Retail lending & collections](./15-banking-loan-portfolio-mis/)  11 | Applications, loan balances, repayment schedules and collections | Uses `SUMIF` / `SUMIFS` to pull lending totals by month and, when selected, by region. |
| 16 | [Aarvika Industrial Services — Corporate finance and FP&A](./16-financial-performance-mis/)  12 | Budget, journals, settlements, opening cash and assets | Uses `SUMIFS` to feed regional CFO trends and `SUM` / `SUMIF` for all-region and regional headline values. |
| 17 | [Kavach Components — Automotive component production](./17-manufacturing-production-mis/)  13 | Production runs, downtime, quality checks and material usage | Uses `SUMIFS` to total plant-operation measures by month and region; `IF` switches the filter path. |
| 18 | [CartVed Marketplace — Marketplace fulfilment and customer operations](./18-ecommerce-operations-mis/)  14 | Orders, payments, deliveries, returns and marketing spend | Uses `SUMIF` / `SUMIFS` to build the Marketplace Sales time series from the monthly rollup. |
| 19 | [Setu Freight Solutions — Road freight and fleet operations](./19-logistics-fleet-mis/)  13 | Shipments, fleet trips, fuel and delivery activity | Uses `SUMIFS` to total fleet measures for selected months and regions; `SUM` totals the unfiltered set. |
| 20 | [Triveni Connect — Telecom subscribers, billing and service operations](./20-telecom-analytics-mis/)  12 | Subscribers, usage, billing, receipts and support activity | Uses `SUMIFS` to filter subscriber trends by month and region; `IFERROR` supplies a dashboard fallback. |

Across these workbooks, `SUMIF` applies one condition, while `SUMIFS` combines conditions such as month and region. Where present, `IF` switches between an all-region view and a region filter, and `IFERROR` gives a fallback for undefined ratios or other dashboard errors. These dashboards generally read prepared monthly rollups. The table describes the formulas in the supplied files, not how every CSV was originally generated.

## Selected dashboard screenshots

**Hospital management: Executive overview**

![Hospital management executive dashboard](./11-hospital-management-mis/screenshots/executive-overview.png)

**Manufacturing: Plant operations**

![Manufacturing plant operations dashboard](./17-manufacturing-production-mis/screenshots/plant-operations.png)

The screenshots show synthetic data from the supplied workbooks. Desktop Excel refresh and interactive behavior were not independently tested for this release.
