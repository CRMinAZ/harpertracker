# HarperTracker (iPad-friendly web app)

A lightweight, offline-capable (when served with HTTPS) web app to build book timelines, tag characters, and color‑code events. Data is stored privately in your browser via localStorage. Export/Import JSON anytime.

## What’s inside
- Create multiple timelines (e.g., Book 3, Book 4)
- Add events with datetime, description, character tags, and a color
- Filter by date range or character
- Inline edit titles/descriptions; change colors and tags
- Sort chronologically, Print, Export/Import JSON
- PWA manifest + service worker for “Add to Home Screen” install (when served over HTTPS or localhost)

## How to use on iPad
### Option A — Quick test (no install)
1. AirDrop or upload this folder to iCloud Drive.
2. Open `index.html` in Safari (use a local web server app if Safari won’t open from Files).
   - Apps like **“Web Server for iOS”** (free) or **a-Shell** can serve a folder at `http://<your-ip>:<port>`.
3. The app will save your data locally in Safari.

### Option B — Add to Home Screen (best experience)
To show the “Install” prompt and enable offline caching, iOS requires the site to be served over **HTTPS** (or `localhost`). Two easy paths:
- **GitHub Pages**: Drop this folder into a GitHub repo and enable Pages. Then open the URL in Safari and tap **Share → Add to Home Screen**.
- **Local server on your Mac**: Run a local HTTPS server and open the LAN address on your iPad. (Ask Ben if you want this set up step-by-step.)

> Note: A service worker won’t register from `file://` paths. The app still works as a normal webpage without install/offline caching.

## Desktop (optional)
Open `index.html` in any modern browser. Your data stays in that browser profile.

## Backup
Use **Export** to download a `harpertracker-data.json` file. Use **Import** to load it back.

— Made for Charles by Ben.
