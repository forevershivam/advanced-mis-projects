# Aarohan Health — Hospital Management MIS

This case study uses synthetic hospital records for January–December 2025. The nine source tables contain 34,108 rows.

## Open the workbook

Open the workbook in Excel 365. It contains three dashboards: Executive, Clinical and Revenue. Use the hospital selector in cell B3 on each dashboard. Each view has seven KPIs, monthly reporting and two charts. The screenshots below show the Executive and Clinical views only.

The dashboards read a prepared rollup from the `Monthly` sheet. Its 48 hospital-month rows include a separate all-hospital group. The workbook and CSV files are snapshots; editing the CSVs or workbook source tabs does not rebuild the rollup.

I haven’t verified interactive behaviour in desktop Excel. These workbooks do not use native PivotTables, Power Query, Power Pivot or DAX.

## Relationships

Hospitals.HospitalID → Doctors, Encounters, Billing, Claims, Labs, Feedback, BedDaily. Doctors.DoctorID and Patients.PatientID → Encounters; Encounters.EncounterID → Billing, Claims, Labs, Feedback. BedDaily key is HospitalID + Date.

Dates are stored as ISO text and month keys use `YYYY-MM`.

## Business insights

- 8,500 encounters; 2,010 admissions.
- Net billed ₹9,10,48,037; outstanding ₹72,19,641 (7.9%). Prioritize pending insurance and patient balances.
- Bed occupancy 6.2% across licensed capacity; this deliberately low-volume synthetic sample suggests spare capacity, not real hospital benchmarks.
- 281 rejected claims of 3,776; audit denial causes (not captured in this dataset).
- Average waiting time 49.7 minutes; review scheduling by department.
- All amounts represent billing/receipts, not accounting revenue recognition. Stay days count occupied dates including admission day, excluding discharge day. No clinical conclusions from synthetic data.

## Project files

- [Excel workbook](01_Hospital_Management_MIS.xlsx)
- [Synthetic CSVs, data dictionary and KPI definitions](data/)

## Dashboard screenshots

![Executive overview dashboard](./screenshots/executive-overview.png)

![Clinical operations dashboard](./screenshots/clinical-operations.png)
