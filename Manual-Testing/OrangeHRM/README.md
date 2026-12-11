# OrangeHRM — Manual Testing Portfolio

## Project overview
Manual functional and exploratory testing of the public OrangeHRM demo application, focusing on employee management and leave-type configuration. The objective was to practice structured QA coverage, document observed behavior, and distinguish confirmed results from findings requiring further verification.

## Scope
- **Leave → Configure → Leave Types:** required-field validation, create/edit/delete flows, duplicate-name checks, length constraints, special characters, and cancellation.
- **PIM → Add Employee:** required fields, employee creation, ID behavior, and cleanup of test records.
- **PIM → Employee List:** searching, filtering, resetting, sorting, pagination, selection, and navigation.
- **PIM → Personal Details:** field-level validation for names, Employee ID, gender, and date of birth.

## Execution summary
| Status | Count |
|---|---:|
| PASS | 55 |
| NEEDS REVIEW | 8 |
| POTENTIAL BUG | 2 |
| PENDING VERIFICATION | 1 |
| NOT TESTED | 1 |
| **Total** | **67** |

**Interpretation:** These are documented scenario statuses, not a claim of full OrangeHRM coverage. PASS applies only to the behavior actually checked. Potential bugs are *not* confirmed defects.

## Key observations
- **TC-66:** Invalid date of birth `2026-02-30` remained in the input after focus was moved away, with no field-level validation shown.
- **TC-67:** Future date of birth `2030-01-01` could be typed and remained after blur, even though the date picker stopped at 2026.
- **TC-31:** Search for Employee ID `ATPValue` showed 16 records; duplicate-ID interpretation requires controlled-data verification.
- **TC-64:** Duplicate-ID validation appeared for one existing ID but not for `0001`; the latter may belong to the employee being edited.
- **TC-47:** Supervisor-column sorting was not tested because the column was blank.

## Test environment and limitations
- Application: OrangeHRM public demo (shared, potentially mutable data).
- Testing type: manual functional and exploratory testing.
- Existing employees' Personal Details were **not saved** during validation experiments.
- Some historical step-by-step evidence was not preserved; consult the workbook's *Execution Scope / Notes* rather than assuming unrecorded steps or requirements.
- No confirmed defect is claimed based solely on field-level behavior without save/persistence verification.

## Repository contents
- `OrangeHRM_Test_Cases_and_Bug_Reports.xlsx` — test cases, potential findings, observations, and execution summary.
- `OrangeHRM_Test_Summary_Report.pdf` — one-page execution summary and limitations.
- `README.md` — project description and coverage summary (this file, rename on upload).

## Recommended follow-up
Verify date validation and ID uniqueness in a controlled test environment using dedicated test data and documented requirements; update statuses based on reproducible evidence.
