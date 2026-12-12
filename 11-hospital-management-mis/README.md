# Aarohan Health — Hospital Management MIS
Fictional Indian hospital group; Jan–Dec 2025; 34,108 synthetic source rows.
Open the XLSX in Excel 365. Executive, Clinical and Revenue dashboards each have a hospital selector in B3, seven KPIs, monthly reporting and two charts. Monthly contains 48 preaggregated hospital/month rows including a separate All group. Dashboard calculations are formula-driven. Source tabs contain the original nine tables.
## Refresh
The workbook is a validated snapshot, not a native live data model. To refresh after editing, save the nine updated source tables into `data/cleaned/` as CSV files, from `data/` run `python refresh_monthly.py`, and paste Monthly_refresh.csv into Monthly!A1:X49 as values. Dashboard formulas and charts update from Monthly. Keep the 2025 period and three existing hospital IDs. Raw and cleaned files are identical because the generated sources are clean.
## Relationships
Hospitals.HospitalID → Doctors, Encounters, Billing, Claims, Labs, Feedback, BedDaily. Doctors.DoctorID and Patients.PatientID → Encounters; Encounters.EncounterID → Billing, Claims, Labs, Feedback. BedDaily key is HospitalID + Date.
## Limitations
No native PivotTables, Power Query, Power Pivot or DAX. Dates are ISO text; month keys are YYYY-MM. Occupancy is unusually low due to the original synthetic admission volume, not a real-world benchmark. No real patient data.

## Business insights

- 8,500 encounters; 2,010 admissions.
- Net billed INR 91,048,037; outstanding INR 7,219,641 (7.9%). Prioritize pending insurance and patient balances.
- Bed occupancy 6.2% across licensed capacity; this deliberately low-volume synthetic sample suggests spare capacity, not real hospital benchmarks.
- 281 rejected claims of 3,776; audit denial causes (not captured in this dataset).
- Average waiting time 49.7 minutes; review scheduling by department.
- All amounts represent billing/receipts, not accounting revenue recognition. Stay days count occupied dates including admission day, excluding discharge day. No clinical conclusions from synthetic data.

## Project files

- [Excel workbook](01_Hospital_Management_MIS.xlsx)
- [Source data and existing refresh utilities](data/)

## Verification scope

Supplied refresh script reran successfully; output matches supplied rollup. The original workbook and its dashboards were retained. This is a snapshot-based MIS, not native automatic Excel refresh. Identical raw/cleaned CSVs have been deduplicated. Existing refresh scripts are retained only to support the original workflow.

## Final formatting and refresh files

Cell fonts use Arial; larger dashboard KPI text is preserved for legibility. Freeze panes have been removed. Existing dashboard logic, charts and rollup values are unchanged. The existing Python refresh utility is provided separately in the optional refresh-tools archive, not in this portfolio folder. To use it, extract it back into this project’s `data/` folder. Without it, this is a snapshot and does not automatically rebuild the rollup from edited source tables. No fresh end-to-end Excel Desktop validation was performed.

## Dashboard screenshots

![Executive overview dashboard](./screenshots/executive-overview.png)

![Clinical operations dashboard](./screenshots/clinical-operations.png)

These screenshots are from the supplied workbook and use synthetic data.

Excel desktop refresh and interactive functionality were not independently tested for this publication. The workbook and CSVs are supplied unchanged.
