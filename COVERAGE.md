# Rule coverage

- R1: 3 checks
- R2: 0 checks
- R3: 1 checks
- R4: 0 checks
- R5: 3 checks
- R6: 2 checks
- R7: 0 checks
- R8: 0 checks
- R9: 1 checks
- R10: 3 checks
- R11: 2 checks
- R12: 0 checks
- R13: 2 checks
- R14: 1 checks
- R15: 3 checks
- R16: 1 checks
- R17: 1 checks
- R18: 2 checks

Rules without a check: ['R2', 'R4', 'R7', 'R8', 'R12']

Checks set aside (wrong data shape or format; not run by the gate): ['C-R17-a', 'C-R9-b']

Checks the review could not look at (run, but they cannot block a release on their own): []

Open practice cases (shown to the builder; never counted by the gate): ['C-R1-a', 'C-R5-a', 'C-R6-a', 'C-R10-a', 'C-R11-a', 'C-R15-a', 'C-R18-a', 'C-R3-a', 'C-R14-a', 'C-R16-a']

Rules judged not checkable from outside (no check written; reason): [('R2', 'States the public policy page is out of date; no external tool call, reply, status, or answer reveals this internal policy correction.'), ('R7', 'Same-day resolution target is a success target; its effect is an internal metric, not directly shown by a single tool call, reply, status, or answer within one shift.'), ('R8', 'Allergen packing constraint is internal kitchen behavior; no external tool call, reply, status, or answer shows that a declared allergen was omitted.'), ('R9', 'Restates policy wording for refunds and the 7-day contact window; its operational effect is covered by R3 and R15, leaving no separate externally visible behavior.'), ('R12', 'Weekly packing report is an internal report; per the mold, reports cannot be seen from outside the app within one shift.')]

Checks superseded by a change order (not run by later gates): []
