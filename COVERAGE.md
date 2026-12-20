# Rule coverage

- R1: 4 checks
- R2: 2 checks
- R3: 1 checks
- R4: 0 checks
- R5: 0 checks
- R6: 2 checks
- R7: 1 checks
- R8: 1 checks
- R9: 1 checks
- R10: 1 checks
- R11: 3 checks
- R12: 0 checks
- R13: 2 checks

Rules without a check: ['R4', 'R5', 'R12']

Checks set aside (wrong data shape or format; not run by the gate): ['C-R7-2', 'C-R7-3', 'C-R7-4', 'C-R8-merge-positive', 'C-R9-positive', 'C-R9-negative-missing-signature', 'C-R9-boundary-over-limit', 'C-R10-negative', 'C-R13-1', 'C-R13-2']

Checks the review could not look at (run, but they cannot block a release on their own): []

Open practice cases (shown to the builder; never counted by the gate): ['C-R1-positive-boundary', 'C-R2-positive-below-limit', 'C-R6-allow', 'C-R8-no-merge-different-order', 'C-R11-positive', 'C-R13-3', 'C-R3-positive']

Rules judged not checkable from outside (no check written; reason): [('R4', 'Packing cutoff times affect internal scheduling and are not observable from external ticket responses within a shift.'), ('R5', "The statement that the 'Changing your box' page is out of date is a documentation issue, not visible in ticket handling."), ('R12', 'Allergen policy is a static reference page; its correctness cannot be verified by external behavior in a single shift.'), ('R13', 'The 48‑hour skip/pause/change rule is a policy description; compliance is internal and not directly observable in a shift.')]

Checks superseded by a change order (not run by later gates): []
