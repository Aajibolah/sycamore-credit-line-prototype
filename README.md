# Sycamore credit line prototype

Clickable prototype of a secured working-capital credit line: a business-owner phone app (draw funds, track a drawdown paid within five hours, clean and flagged scenarios) and a credit-officer console (each check shows its data and policy threshold).

It is a single static file, `index.html`. No build step, no dependencies, no backend. All figures are sample data.

## Run locally

Open `index.html` in a browser. Deep links: `#owner` and `#officer`.

## Deploy

**GitHub Pages (set up already):** every push to `main` runs `.github/workflows/pages.yml` and publishes the site.
One-time: repo **Settings → Pages → Source: GitHub Actions**. The live URL appears in the workflow run.

**Any static host (Netlify, Vercel, cPanel):** upload `index.html`. Nothing else is needed.
