# MEDORA — AI-Powered Smart Healthcare Navigator

**Care That Finds Its Way to You.**

MEDORA is a single-file, bilingual (**English & Hindi**) healthcare navigation web app designed as a Bhopal MVP. It connects symptom-to-specialty guidance, verified hospital discovery on an interactive map, transparent medical cost comparisons, and a local care/expense hub.

## Features

- **Bilingual AI Navigator (EN / हिंदी):** Rule-based symptom-to-specialty triage with structured care plans and immediate **108 emergency escalation** for red-flag symptoms. No diagnosis or prescriptions.
- **Interactive Hospital Map:** Leaflet.js map with ArcGIS World Street Map overlay featuring 8 Bhopal facilities (Government, Trust, and Private), distance calculation from selected Bhopal localities, and filters by specialty, type, insurance/scheme, and distance.
- **Cost Compare:** Indicative Bhopal price ranges across 12+ procedures and diagnostics with Chart.js floating-bar comparisons, budget ceiling slider, room/imaging tier toggle, and source/assumption notes (Dec 2026).
- **My Care Hub:** Family profile switcher (`Self`, `Mother`, `Father`), hospital shortlist, local OPD appointment request log, and treatment expense tracker with budget progress bar and Chart.js breakdown (persisted via `localStorage`).
- **Trust & Model Overview:** Non-negotiable safety and cost transparency guardrails, freemium/B2B/partnership model, and architecture roadmap.

## Tech Stack

- HTML5 + Tailwind CSS (CDN `3.4.17`)
- Vanilla JavaScript (`localStorage` persistence)
- [Leaflet.js](https://www.google.com/search?q=https%3A%2F%2Fleafletjs.com%2F) + ArcGIS World Street Map tiles
- [Chart.js](https://www.google.com/search?q=https%3A%2F%2Fwww.chartjs.org%2F) (`4.4.1`)
- [Lucide Icons](https://www.google.com/search?q=https%3A%2F%2Flucide.dev%2F) (`0.460.0`)

## Run Locally

Open `index.html` directly in any modern browser (Chrome, Edge, Safari, Firefox). No build step or server installation is required.

> **Note:** An internet connection is needed to load Tailwind CSS, Leaflet map tiles, Chart.js, Lucide icons, and Google Fonts from their CDNs.

## Deploy with GitHub Pages

1. Push `index.html` and `README.md` to your GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment → Source**, select **Deploy from a branch**.
4. Choose `main` and `/ (root)`, then click **Save**.
5. Your live site will be available at `https://<your-username>.github.io/<repo-name>/`.

## Disclaimer

MEDORA provides specialty navigation and indicative cost ranges only — not medical diagnosis, prescriptions, or guaranteed hospital quotes. In a medical emergency, call **108** immediately.
