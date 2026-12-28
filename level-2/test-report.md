# Test Report: Module 1.4 Summary Table

Tested `level-2/module-1.4-summary.md` against the four tests in `level-2/scope.md`,
comparing the table side by side with my Module 1.4 Deliverable PDF.

## Results

| # | Test | Result |
|---|---|---|
| 1 | The table has exactly 7 rows, one per step | Pass |
| 2 | Each row's Owner matches the original | Pass |
| 3 | Each row's Goes in and Comes out match the original | Pass |
| 4 | The table displays as a table in GitHub's preview | Pass |

## Notes
- Steps 2, 5 and 7 show "Not stated" under Goes in. The original never names an
  input for those steps, so this matches. The agent flagged it instead of guessing.
- The table leaves out two details from Section 2 that don't fit the four columns:
  the remark that step 1 can happen before the statement arrives, and the
  "Bottom line" sentence after the steps.

## What did not work
Nothing failed. All four tests passed as written.