# Usability Observation and Source Cross-Check Log (F1-F5)

| Finding | Manual Location | Source Evidence | Severity | Observed Issue |
|---|---|---|---|---|
| F1 | Sec. 3.3.7 (p. 45) | BEACH/Tourism Personnel/automated-reports.js | Moderate | Manual says Export Excel and omits Expired, while the code exports a .csv file (`Tourism_Report_*.csv`) and lists Expired. |
| F2 | Sec. 3.2.3.1 (p. 27) | BEACH/Beach owner page/qr-logbook.js | Moderate | Step 2 only mentions Retrieve Existing QR Code and omits first-time Generate QR Code and admin-disabled notice. |
| F3 | Sec. 3.1.9 & 3.2.3.2 | BEACH/Beach owner page/walk-in-registration.html | Minor | Mixed guest type and Beach Operator Walk-in Record sidebar / Today's Walk-ins modal are undocumented. |
| F4 | Sec. 3.3.4 & 3.2.2.5 | system-configuration.html & reservation-script.js | Moderate | Fourth SMS Notifications (PhilSMS) tab has no guide; Check In only appears on the exact reservation date. |
| F5 | Front Matter, p. 15, Back | User Manual v1.0.0 PDF | Minor | Raw `**Bold text` (p. iv), VMGO typos (p. v), TOC +1 page shift from Sec. 3.1.8, Note box overlap (p. 15), no changelog/maintenance protocol. |
