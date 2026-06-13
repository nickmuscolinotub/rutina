# Rutina 🇨🇴 — Routine + Tracker

A personal fitness routine + tracker. Single-page app, **works fully offline**, installable to your phone's home screen (PWA). All data is stored locally in your browser (`localStorage`) — no backend, no login.

## Features
- **Daily Routine** — one consolidated weekday timeline (24h clock) with a tappable training split.
- **Tracker** — Workout Log + Body Metrics (weight, sleep) with trend charts.
- **Backup & Restore** — export/import your data as a JSON file (under the Tracker tab).
- Offline-capable via a service worker; React/Tailwind are vendored locally.

## Deploy to GitHub Pages
1. Create a new repository on GitHub (e.g. `rutina`).
2. Push this folder to it:
   ```bash
   git remote add origin https://github.com/<you>/rutina.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, pick `main` / `/ (root)`, Save.
4. Wait ~1 min, then open `https://<you>.github.io/rutina/` on your phone and **Add to Home Screen**.

## Updating later
Edit `index.html`, bump the `CACHE` version in `sw.js` (e.g. `rutina-v2`) so phones pull the new version, commit, and push.
