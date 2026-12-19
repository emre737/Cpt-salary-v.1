# Roster Pay Premium V6.11.2 — Instructor Duty Days Visibility

Based directly on V6.11.1.

Change
- Captain + Instructor = Yes: `Instructor Duty Days` is visible.
- Captain + Instructor = No: `Instructor Duty Days` is hidden immediately.
- First Officer: Instructor controls and Instructor Duty Days remain hidden.

No calculation changes
- Duty/Night/STBY/RSV/SIM/TK-SIM/layover/pay rules unchanged.

Validation
- JavaScript syntax PASS.
- Exact source diff PASS: only version + Instructor visibility event logic changed.
- 27 previously supplied real roster PDFs are numerically identical to V6.11.1.
- December TK-SIM result remains 118:47 Duty / 07:10 Night.
- COV/SKD, FO September, November SIM, overnight SIM, month-boundary and prior Captain baselines unchanged.
