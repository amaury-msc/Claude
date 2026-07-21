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

## Contact enrichment (Phone / Email columns)
The dashboard's data model has **no phone or email fields** (verified against the report's
conceptual schema). These columns were added by researching public sources — Yelp, Yellow
Pages, official business sites, Google/Apple Maps listings, and business directories — for
each of the 269 unique business locations, matching on street address and city.

- **Phone:** found for **243 of 269 businesses** (~90%), covering **422 of 459 rows**.
- **Email:** found for only **10 businesses** — restaurants rarely publish a public email.
- Blanks are food trucks, permanently-closed spots, non-food entities, private clubs, or
  venues with no confidently address-matched public listing. Nothing was guessed or fabricated.

**These contact values are best-effort and unverified.** Confirm a number before relying on
it; a chain's number may be a corporate or store-wide line rather than the specific location.
