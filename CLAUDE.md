# Gympie Christmas Lights 2026

Single-page map of the 2026 Gympie Christmas lights displays (from the council flyer).

- `index.html` is the whole app: HTML, CSS and JS in one file. No build step.
- Map: Leaflet 1.9.4 from cdnjs. The road lines are drawn from an encoded `ROADS` string (from OpenStreetMap); there are no map tiles.
- Data: the `RAW` array near the top of the script — one row per display: area, address as listed, address for directions, categories, viewing type, lat, lon.
- Features: filter chips, search, area jump buttons, directions links, a tour of up to 10 stops that opens in Google Maps, and a "How to" popup (shows once on first visit via localStorage key `gcl26-help`).

## Hosting
- Netlify project: `gympiechristmaslights2026` (https://gympiechristmaslights2026.netlify.app), free plan.
- Each production deploy costs 15 credits (300 credits/month), so batch changes before deploying.
- GitHub repo: https://github.com/bails5499/GympieChristmasLights (empty when this file was written). Plan: push `index.html` here, then link the repo in Netlify (no build command, publish directory `/`) so each push deploys automatically.
