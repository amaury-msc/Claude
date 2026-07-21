# Carson City Food Inspection — Cold Hold / Temperature / Refrigeration & B-Grade Violations

**Deliverable:** `Carson_City_Cold_Hold_Temperature_Violations.xlsx`
**Data pulled:** 2026-07-21 (dashboard updates nightly)

## Source
Carson City Health & Human Services Environmental Health food inspection dashboard
(Power BI, US Gov cloud):

https://app.powerbigov.us/view?r=eyJrIjoiZDg5MjZlOTMtYzQxNC00ZTZkLTkxZmYtMmI1ODMyMmQ1YmViIiwidCI6IjdlM2Q0MDE5LTJhNGEtNDVlNi1iODc4LTBhOWFiOTU5MTAxNiJ9

The dashboard exposes ~18 months of inspections for currently-open establishments.

## What was extracted
The report's `BusinessList` table was queried directly (Power BI `querydata` API,
anonymous resource key), returning all **1,863** inspection records, each with a
"Grade Panel" (grade, name, inspection date, address, type) and a "Violation" list
(code, criticality, points, description).

## Selection criteria
An inspection is included if any violation text contains **"cold hold" / "cold-holding"**,
**"temperature"**, or **"refrigerat\*"** (covers cold-holding and hot-holding temperature
violations, refrigeration, and refrigerators). The letter grade is reported for each row but
is not itself a selection criterion.

## Result
- **459** qualifying inspections across **267** unique businesses
- By grade: A = 411, B = 41, C = 5, Closed = 2

## Columns
Business Name · Address · City · State · Zip · Inspection Date · Grade ·
Reason Flagged · Violation Description · Report Link

**Link note:** this Power BI report has no per-business permalink. The Report Link
opens the full dashboard; search it by the row's Business Name to see that
establishment's card and full violation detail.
