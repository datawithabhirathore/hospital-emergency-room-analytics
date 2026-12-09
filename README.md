# Hospital Emergency Room Analytics Dashboard | Microsoft Excel

An interactive Excel dashboard project for exploring emergency-room patient flow, waiting time, admission patterns, patient satisfaction, age groups, gender distribution, and department referrals.

## Project files

- `Hospital_Emergency_Room_Dashboard.xlsx` — original Excel workbook, including the dashboard and supporting analysis sheets.
- `Hospital_Emergency_Room_Data.csv` — supplied source dataset.
- `Hospital_ER_Dashboard.png` — dashboard preview.
- `Hospital_Emergency_Room_Analytics_Portfolio.pdf` — project portfolio document.

## Dashboard preview

![Hospital Emergency Room Dashboard](Hospital_ER_Dashboard.png)

## Workbook structure

The supplied workbook contains three sheets:

1. **Dashboard** — visual dashboard with KPI cards and charts.
2. **Pivot Report** — supporting pivot-based summaries.
3. **Daily ER No of patient** — daily patient-count trend.

The workbook package contains PivotTable definitions, PivotCaches, a slicer, chart objects, and an embedded Excel data model. The original workbook is included without editing its internal calculations or cached results.

## Dashboard features

- Total patient count
- Average patient wait time
- Patient satisfaction score
- Admission status comparison
- Patients attended within target time versus delayed
- Gender distribution
- Patient count by age group
- Department referral distribution
- Year and month filtering in the dashboard view

## Tools and skills demonstrated

- Microsoft Excel
- Power Query (as described in the project documentation)
- Power Pivot / Excel Data Model
- PivotTables
- Dashboard design and data visualization
- KPI reporting
- Healthcare operations analytics

## Data notes and interpretation

The supplied CSV contains **9,216 rows and 12 columns**. A check of the supplied CSV found **no exact duplicate rows**. The `Department Referral` field has 5,400 blank values, and `Patient Satisfaction Score` has 6,699 blank values; these blanks should not be interpreted as zero or as a confirmed category without an explicit business rule.

The dashboard screenshot shows a selected view with **464 patients**, **35.19 minutes** average wait time, and **5.09** satisfaction score. The saved Pivot Report in the supplied workbook shows a patient count of **991**, an average wait time of approximately **35.54 minutes**, and an average satisfaction score of approximately **4.95**. These are different saved/filter states or cached summaries, so they are intentionally reported separately rather than combined as if they were the same view. Refreshing PivotTables or changing slicers in Excel may change the displayed results.

The workbook also includes two similarly named patient-admission flag fields in the source CSV (`Patient Admission Flag` and `Patient Admission Flag.1`). Review the source-field mapping before changing the workbook's model or calculations.

## How to use

1. Download the `.xlsx` workbook and open it in Microsoft Excel (desktop recommended for the full interactive workbook experience).
2. Use the dashboard's available year/month controls to explore the reporting view.
3. Review the `Pivot Report` and `Daily ER No of patient` sheets for supporting summaries.
4. The CSV is included separately as the supplied source data.

## Scope

This is a descriptive dashboard project. It summarizes the supplied patient dataset and does not establish clinical conclusions or prove that any operational change caused a patient outcome.
