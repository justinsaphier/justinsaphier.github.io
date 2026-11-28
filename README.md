# justinsaphier.github.io

Personal site and the **AI-Powered Investment Tracker**.

- **Live demo (no account needed):** https://justinsaphier.github.io/investments.html?demo=1
- **Live tracker:** https://justinsaphier.github.io/investments.html
- **Home page:** https://justinsaphier.github.io

## Investment Tracker

A full-stack web app for following a stock portfolio.

- Real-time price changes with cross-device sync
- Automated daily portfolio-summary emails and alerts (GitHub Actions on a schedule)
- A keep-alive workflow so the hosted backend stays responsive
- A demo mode (`?demo=1` or the button on the sign-in screen) with a sample portfolio and simulated prices; it never calls the backend or saves data

**Stack:** Node.js (Express) backend on Render · MongoDB · GitHub Actions · static front end on GitHub Pages

## Layout

| Path | What it is |
|---|---|
| `index.html` | Home page with links to projects |
| `investments.html` | Investment tracker front end |
| `backend/` | Node.js API (`server.js`), Render config, environment example |
| `.github/workflows/` | Daily email and keep-alive jobs |

Secrets live in environment variables on Render and in GitHub Actions secrets, never in the repo (see `backend/.env.example`).
