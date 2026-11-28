# Study Tracker (Android)

A lightweight, offline-first study tracker for IIT JAM Biotechnology, GAT-B and TIFR preparation.

## Files
- `index.html`: complete app
- `manifest.webmanifest`: install metadata
- `sw.js`: offline cache for HTTPS hosting

## Quick use on Android
1. Download and extract `study_tracker_android.zip`.
2. Open `index.html` in Chrome or a mobile code editor that can preview HTML.
3. Data is saved in that browser's local storage.

For a home-screen installable PWA with offline caching, host the extracted folder on an HTTPS static host (for example GitHub Pages), open its URL in Chrome, then use Chrome menu > Add to Home screen / Install app. Service workers do not run from `file://`, so the PWA install/offline cache requires HTTPS hosting.

## Features
- Add exams, subjects and units; manually update planned/completed lecture counts
- Pending lecture and completion calculations
- Unit-wise test records, scores, percentage, question counts and mistake notes
- Revision log and due-date labels
- Daily planner with task completion
- Dashboard, weak-unit view, study streak and reports
- Print report / Save as PDF
- CSV exports for spreadsheet apps (Excel-compatible)
- JSON full backup and restore

## Data and limitations
- Data stays in the browser on the device; clearing browser data can erase it.
- Export JSON backups regularly. Import replaces current data.
- No cloud sync or automatic cross-device backup is included.
- Study streak is based on completed planner tasks, not passive app use.
- Test percentage is marks obtained / maximum marks. Question accuracy is correct / (correct + incorrect).
