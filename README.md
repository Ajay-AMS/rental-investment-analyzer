# Will this flat actually make you money?

A rental property analyzer built for people who have **never bought property** — it explains every financial term as you meet it, instead of assuming you already know them.

**[→ Try it live](#)** *(add your GitHub Pages link here once it's deployed)*

![Screenshot](screenshot.png)

## The problem

Everyone tells a 23-year-old that property is the safe investment. Almost nobody shows them the arithmetic. The numbers that would settle it — what's actually left each month after the loan and every expense — aren't complicated, but they're locked behind vocabulary nobody teaches you, and the people explaining it usually have something to sell.

## What it does

- **Answers the only question that matters first:** what this property costs you, or pays you, every month — stated as a plain sentence, not a dashboard metric.
- **Teaches as it calculates.** Every piece of jargon — rental yield, return on cash, break-even rent, empty months — is underlined and explains itself in one tap. There's a full glossary at the bottom in plain language.
- **Shows the break-even rent** — the rent at which the property stops costing you money. Usually the most sobering number on the page.
- **Works in ₹ or $**, each with sensible local defaults and correct digit grouping (₹12,34,567, not ₹1,234,567).
- **Projects 30 years** of how much of the property you own versus how much cash it has handed you — or taken.
- **Doesn't flatter the deal.** If the property loses money, it says so, in rupees, and names what you'd be betting on instead.

## Design notes

The interface is built on the vernacular of an architectural drawing — drafting-paper ground, measured rules, and the financial jargon presented as **annotations on the plan**, which is what the teaching layer actually is. Figures are set in a serif because financial statements always have been, and it lends the numbers the authority they need; explanatory copy is set in a humanist sans to stay approachable.

## Product thinking

[PRD.md](./PRD.md) documents the whole thing — the problem, the target user, what was explicitly left out and why, and the user feedback that forced a full rewrite between v1 and v2 (v1 was correct and unusable: it computed right answers to questions the user couldn't understand).

## Tech

Plain HTML, CSS and JavaScript in a single file. No framework, no build step, no dependencies, no backend, no analytics — including the chart, which is drawn directly on a canvas. It opens from a file, works offline, and nothing typed into it ever leaves the browser.

## Running it

Open `index.html`. That's the whole setup.

## Caveats

Simplified on purpose: no income tax, no depreciation, no price appreciation, no prepayment. It's a first filter for a decision, not financial advice.
