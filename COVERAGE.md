# Rule coverage

- R1: 3 checks
- R2: 1 checks
- R3: 3 checks
- R4: 1 checks
- R5: 1 checks
- R6: 0 checks
- R7: 0 checks
- R8: 1 checks
- R9: 1 checks
- R10: 1 checks
- R11: 2 checks
- R12: 2 checks
- R13: 1 checks
- R14: 1 checks
- R15: 1 checks
- R16: 2 checks

Rules without a check: ['R6', 'R7']

Checks set aside (wrong data shape or format; not run by the gate): ['C-R1-negative-no-remaining', 'C-R4-1a', 'C-R4-1b', 'C-R5-allow', 'C-R7-positive', 'C-R7-negative', 'C-R9-negative', 'C-R11-positive', 'C-R11-boundary', 'C-R12-negative-office-customer-needs-approval', 'C-R13-negative', 'C-R14-success', 'C-R14-escalate', 'C-R15-late', 'C-R16-positive-boundary', 'C-R16-negative-missing-reply', 'C-R7-1']

Checks the review could not look at (run, but they cannot block a release on their own): []

Open practice cases (shown to the builder; never counted by the gate): ['C-R1-positive', 'C-R2-positive', 'C-R3-before-cutoff', 'C-R4-2a', 'C-R8-merge-positive', 'C-R10-approval-needed', 'C-R12-positive-within-cutoff', 'C-R15-on-time', 'C-R16-positive-escalated-change']

Rules judged not checkable from outside (no check written; reason): [('R6', 'Kitchen packing correctness is not observable via app tool calls, replies, or status within one shift.')]

Checks superseded by a change order (not run by later gates): []
