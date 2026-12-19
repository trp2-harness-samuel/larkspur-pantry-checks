# Rule coverage

- R1: 2 checks
- R2: 0 checks
- R3: 2 checks
- R4: 1 checks
- R5: 2 checks
- R6: 2 checks
- R7: 1 checks
- R8: 0 checks
- R9: 2 checks
- R10: 0 checks
- R11: 1 checks
- R12: 4 checks
- R13: 1 checks
- R14: 2 checks
- R15: 1 checks
- R16: 2 checks
- R17: 4 checks
- R18: 2 checks

Rules without a check: ['R2', 'R8', 'R10']

Checks set aside (wrong data shape or format; not run by the gate): ['C-R1-after-cutoff', 'C-R1-boundary-exact-cutoff', 'C-R2-before-cutoff', 'C-R2-after-cutoff', 'C-R2-at-cutoff-boundary', 'C-R5-03', 'C-R7-1', 'C-R9-1-positive', 'C-R9-3-boundary-48h-before-cutoff', 'C-R11-01', 'C-R11-03', 'C-R11-04', 'C-R13-late', 'C-R14-merge-negative-already-merged', 'C-R15-after-cutoff', 'C-R17-04', 'C-R4-negative', 'C-R10-a']

Checks the review could not look at (run, but they cannot block a release on their own): []

Open practice cases (shown to the builder; never counted by the gate): ['C-R3-01', 'C-R5-01', 'C-R6-merge-positive', 'C-R9-2-negative-after-cutoff', 'C-R12-positive', 'C-R16-01', 'C-R17-01', 'C-R18-positive']

Rules judged not checkable from outside (no check written; reason): [('R8', "Success target for same-day resolution across all customers; not observable from a single ticket's tool calls, replies, or status within one shift.")]

Checks superseded by a change order (not run by later gates): []
