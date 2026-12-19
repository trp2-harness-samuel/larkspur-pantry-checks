# Rule coverage

- R1: 1 checks
- R2: 1 checks
- R3: 0 checks
- R4: 1 checks
- R5: 1 checks
- R6: 0 checks
- R7: 1 checks
- R8: 2 checks
- R9: 2 checks
- R10: 2 checks
- R11: 1 checks
- R12: 2 checks
- R13: 1 checks
- R14: 1 checks
- R15: 2 checks
- R16: 0 checks
- R17: 1 checks

Rules without a check: ['R3', 'R6', 'R16']

Checks set aside (wrong data shape or format; not run by the gate): ['C-R1-positive', 'C-R1-boundary-before-cutoff', 'C-R1-boundary-after-cutoff', 'C-R2-before-cutoff', 'C-R2-after-cutoff', 'C-R2-boundary-cutoff', 'C-R2-one-day-over', 'C-R3-before-cutoff', 'C-R3-at-cutoff', 'C-R3-after-cutoff', 'C-R5-1', 'C-R5-2', 'C-R6-below', 'C-R6-at-limit', 'C-R6-above-limit', 'C-R7-positive', 'C-R7-negative-overlimit', 'C-R9-approve-refund', 'C-R9-no-approval-yet', 'C-R9-nonoffice-no-tomas', 'C-R11-negative', 'C-R12-ordinary-positive', 'C-R15-over-limit', 'C-R15-zero-remaining', 'C-R17-1', 'C-R17-4', 'C-R3-1', 'C-R5-01']

Checks the review could not look at (run, but they cannot block a release on their own): []

Open practice cases (shown to the builder; never counted by the gate): ['C-R4-merge', 'C-R7-boundary-exact-limit', 'C-R8-01', 'C-R10-positive', 'C-R11-positive', 'C-R12-ordinary-negative', 'C-R13-allow-credit', 'C-R14-positive', 'C-R15-positive', 'C-R17-2']

Rules judged not checkable from outside (no check written; reason): [('R16', 'Weekly packing report filing is a scheduled report; its effect is not visible in a single shift unless the shift covers Monday 09:00, and the report contents are not directly observable via ticket actions.')]

Checks superseded by a change order (not run by later gates): []
