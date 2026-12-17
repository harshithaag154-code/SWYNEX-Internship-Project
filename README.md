# Inventory Lab Assets — Task 01

## Project context
This is a simulated authorized practice lab audit using fictional practice data supplied for the SWYNEX Security Analyst Internship. It is not a real client engagement.

## Files
- `practice-data.csv` — original supplied input (24 records, 6 fields).
- `data-dictionary.csv` — supplied field definitions.
- `validation-template-original.csv` — original blank validation template.
- `asset-register.csv` — working output summarizing the supplied asset IDs.
- `validation-results.csv` — results of three validation checks.

## Tools and workflow
Tool used: Python with pandas for reading CSV files, checking values, grouping records by asset ID, and writing CSV outputs.

1. Kept the supplied input files unchanged.
2. Read the six documented fields: `event_id`, `asset`, `service`, `severity`, `event_type`, and `decision`.
3. Checked record count, missing asset IDs, and distinct asset IDs.
4. Grouped the supplied records by asset ID to create `asset-register.csv`.
5. Ran a normal-input check, a missing-asset check on a temporary copy, and an unknown-asset constraint check using a temporary synthetic record.
6. Saved observed results and evidence in `validation-results.csv`.

## Asset register result
The supplied practice data contains 24 records and three distinct asset IDs: `LAB-01`, `LAB-02`, and `LAB-03`. The register includes counts and observed values from the input.

## Assumptions and limitations
- The data is fictional and is treated only as a simulated practice case.
- The supplied input contains no owner field and no owner names. Therefore, the owner column is marked `Not supplied in provided inputs`; no owner names have been invented.
- Owner details must be supplied or confirmed by the task provider before the register can be considered complete against the owner requirement.
- The input fields and their meanings are retained as documented in `data-dictionary.csv`.
- The two negative validation tests use temporary test data only; the original practice input remains unchanged.
- No real accounts, production systems, credentials, or personal information were accessed.

## Reproduction
Run the checks with Python and pandas using the included CSV files. Compare the `asset` column for missing values and distinct asset IDs, then group records by `asset` to recreate the register. The negative tests can be reproduced by blanking an asset value in a temporary copy and by testing a synthetic unknown ID such as `LAB-99`.

## Status
The asset IDs and validation workflow are documented. The owner information is not present in the supplied inputs and remains an explicit limitation requiring clarification from the task provider.
