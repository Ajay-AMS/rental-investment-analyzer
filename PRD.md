# PRD: Rental Property Investment Analyzer

## Problem Statement
First-time real estate investors struggle to quickly tell whether a rental property is actually a good deal. The math (cap rate, cash-on-cash return, true monthly cash flow after all expenses) is simple individually but tedious to compute by hand, and most people either skip it (and overpay) or build a fragile personal spreadsheet. There's no fast, trustworthy way to plug in a listing's numbers and get a clear verdict.

## Goals
- Let a user go from "I found a listing" to "I know if this is a good investment" in under 2 minutes
- Surface the 3 metrics serious investors actually use (cap rate, cash-on-cash return, monthly cash flow) — not vanity numbers
- Show a 30-year projection so users understand long-term equity + cash flow, not just year 1
- Require no login, no backend, no data storage — fully client-side, instant, private

## Non-Goals (v1)
- Not pulling live listing data from Zillow/MLS — manual input only (keeps scope shippable in v1; API integration is a clear v2)
- Not handling commercial/multi-unit properties — single-unit residential rental only
- Not accounting for tax-bracket-specific depreciation benefits — out of scope, flagged as a known simplification
- Not a portfolio tracker across multiple properties — single-property analysis only

## User Stories
- As a first-time investor, I want to enter a property's price, rent, and expenses so I can see if it cash-flows before I make an offer.
- As an investor comparing two listings, I want to see cap rate and cash-on-cash return side by side (mentally) so I can judge which is the better deal.
- As a buyer evaluating a loan, I want to adjust down payment % and interest rate so I can see how financing choices change my returns.

## Requirements (P0 — must ship)
- Inputs: purchase price, down payment %, interest rate, loan term, monthly rent, property tax (annual), insurance (annual), maintenance (% of rent), vacancy rate (%), property management fee (%)
- Outputs: monthly mortgage payment, monthly cash flow, cap rate, cash-on-cash return, total cash needed to close
- 30-year chart: cumulative cash flow + equity built via loan paydown
- All calculations update live as the user types (no "submit" button needed)

## Success Metrics
- A user can get a complete read on a property in under 10 inputs
- Numbers match standard real-estate investment formulas (verified against manual calculation)

## Open Questions
- (v2) Should we add a "deal score" that translates the numbers into a plain-English verdict (e.g., "Good deal" / "Marginal" / "Pass")?
- (v2) Should appreciation rate be a configurable assumption in the 30-year projection?
