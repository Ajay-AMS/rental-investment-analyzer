# 🏠 Rental Property Investment Analyzer

A single-page web app that tells you whether a rental property is a good investment — instantly, with no login, no backend, and no data leaving your browser.

**[→ Live Demo](#)** *(replace this link once GitHub Pages is live — see below)*

## What it does

Enter a property's price, financing terms, rent, and expenses, and it calculates:
- **Monthly cash flow** (what's actually left after mortgage + all expenses)
- **Cap rate** (return independent of financing — the metric investors compare across deals)
- **Cash-on-cash return** (return on the actual cash you put in)
- **30-year projection** of equity built vs. cumulative cash flow

All values update live as you move the sliders — no "Calculate" button, no page reload.

## Why it exists

See [PRD.md](./PRD.md) for the full product requirements doc — the problem statement, goals, non-goals, user stories, and prioritized requirements that shaped what got built (and what was deliberately left out of v1).

## Tech

- Plain HTML/CSS/JavaScript — zero build step, zero dependencies, zero frameworks
- Custom canvas-based chart (no charting library) so the whole thing is one file that works offline
- Deployed as a static site via GitHub Pages

## Running it yourself

Just open `index.html` in any browser. That's it — no `npm install`, no server.

## What I'd build next (v2)

See the Open Questions section of the PRD — the next additions would be a plain-language "deal score" verdict and a configurable appreciation-rate assumption for the 30-year projection.
