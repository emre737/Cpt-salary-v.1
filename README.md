# Roster Pay Premium V6.11.4 — One-Tap PDF Preview

Based on V6.11.3. Salary calculation, PDF report definition, local renderer, and all existing roster and role rules are unchanged.

## PDF export
- Download PDF Report reserves a preview tab synchronously on the user's click, then opens the completed PDF in that tab automatically.
- Existing seven-second primary-renderer timeout, error handling, and bundled local PDF fallback remain unchanged.
- Save PDF / Open PDF / supported Share PDF remain available on the original page in case automatic opening is blocked or unavailable.
- Pending preview closes when report generation fails or when inputs change before completion. Button is reset after completion or failure.

## Validation
- JavaScript syntax checked, exact source-diff scope verified, report-local.js byte-identical to V6.11.3.
- 27 real roster PDFs represented by previously extracted calendar fixtures: 81 browser calculation comparisons (Captain Instructor Yes/No and FO) identical to V6.11.3.
- 81 locally generated PDF files opened and content checked against calculation results.
- Real Chromium click opened a PDF blob preview tab automatically with an iPhone-like user agent.
- Primary renderer missing/throw/rejection/timeout/invalid data/callback, popup blocked/closed/navigation failure, both renderers failing, retry, and pending preview cancellation tested. Fallback Save PDF produced valid reports.
- Physical iPhone/Safari and live CDN renderer not tested; primary-renderer paths exercised using controlled callbacks and error simulations.

## Deployment
Upload every file from the archive to the GitHub Pages repository root, including report-local.js. Replace existing files, refresh the app, confirm V6.11.4 ACTIVE.
