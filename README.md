# HarperTracker v2

Adds **CSV import** and **auto-fetch from URL** so you can keep your timeline in a CSV (e.g., on GitHub) and load it with one tap.

## New features
- Import CSV from local file (Numbers-friendly).
- Settings panel to paste a CSV URL (e.g., GitHub raw link).
- Optional **Auto-fetch on launch** toggle.
- Duplicate guard (title+datetime per timeline).
- Still supports Export/Import JSON for full backups.

## CSV format
Columns: `timeline,title,datetime,tags,color,description`

## GitHub raw URL example
```
https://raw.githubusercontent.com/<username>/harpertracker/main/Book1_Ch1-10_Timeline.csv
```

Paste this into **Settings → CSV auto-load URL**, tap **Fetch CSV now**, or enable **Auto-fetch on launch**.
