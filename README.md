# Roster Pay Premium V6.11.3 — Resilient PDF Export

Based on V6.11.2. Salary calculation, roster parser, role controls and Instructor Duty Days visibility are unchanged.

## PDF export
- Tries the existing PDF renderer; falls back to the bundled, offline-capable `report-local.js` when the renderer is missing, rejects, returns invalid data, or does not return a PDF within seven seconds.
- Corrects the PDF chart's font family to match the configured font.
- Always releases the export button after success or failure, with a visible status message.
- Keeps the generated PDF available for explicit Save PDF / Open PDF actions; Share PDF appears on browsers supporting file sharing. This avoids depending on an asynchronous automatic download on iOS.
- Invalidates an old PDF when roster or calculation inputs change.

## Deployment
Upload all files in the archive to the GitHub Pages repository root, including the new `report-local.js`. Replace existing files. Open the usual Pages URL and use the app's refresh control if necessary. Confirm V6.11.3 ACTIVE.

## Validation
- JavaScript syntax checked.
- 27 real roster PDFs converted to test calendar fixtures; 81 browser calculation comparisons (Captain Instructor Yes/No and First Officer), all identical to V6.11.2.
- 81 locally generated PDFs successfully opened and checked against the calculation outputs.
- Missing primary renderer, synchronous exception, promise rejection, seven-second timeout, invalid output, successful callback, dual failure, retry and stale report invalidation tested in Chromium. Save PDF downloaded valid PDFs with an iPhone-like user agent.
- Sample Captain and FO PDFs visually inspected.
- Physical iPhone/Safari and live CDN availability were not tested in this environment. Primary renderer callback/failure cases were simulated; roster PDF input extraction used prepared calendar fixtures for regression.
