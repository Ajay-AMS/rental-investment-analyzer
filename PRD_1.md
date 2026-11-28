# PRD: "Will this flat actually make you money?"

A rental property analyzer for people who have never bought property.

---

## Version history

| Version | What changed | Why |
|---|---|---|
| v1 | Core calculator: cash flow, cap rate, cash-on-cash, 30-year projection | Prove the math and the model work |
| **v2 (current)** | Added the teaching layer, rewrote for a beginner persona, redesigned the interface, added break-even rent and ₹/$ support | v1 tested as unusable by the actual target user — see below |

**The feedback that drove v2:** v1 was handed to someone in the target segment — early-career, no property experience. Two findings, both fatal:

1. **The vocabulary locked them out.** "Cap rate", "cash-on-cash return", "P&I", "vacancy rate" were all unexplained. The tool computed correct answers to questions the user couldn't understand. A calculator that assumes the knowledge it's meant to supply is useless to a beginner.
2. **It looked like a spreadsheet, so it was read as one.** Generic form styling signalled "internal tool", not "something that will help me", and undercut trust in the numbers.

A third problem surfaced on review: the tool defaulted to US dollars with US-typical values, making it meaningless for an Indian user looking at an Indian flat.

---

## Problem Statement

A 23-year-old two years into their first job is told, constantly, that property is the safe investment. They have no way to check. The arithmetic that would tell them — what's left each month after the loan and every expense — is not hard, but it is buried behind vocabulary they've never been taught, and the people explaining it (agents, builders, relatives) are rarely neutral. So the decision gets made on vibes and social pressure, on the largest purchase of their life.

## Target User

**Primary:** 22–27, salaried, first corporate job, in a metro. Has never bought property. Financial literacy limited to a salary account, maybe a SIP. Is actively being pitched flats.

**Explicitly not the user:** experienced investors, agents, anyone who already knows what a cap rate is. If a trade-off arises between beginner clarity and expert depth, clarity wins.

## Goals

| Goal | How we'd know |
|---|---|
| A complete beginner reaches a confident yes/no in under 2 minutes | Can state what their monthly number is and why, without help |
| The user learns the vocabulary while using the tool, not before | Every term on screen is explained in one tap, in plain words |
| The verdict is honest, including when honesty is unwelcome | Negative cash flow is stated as a rupee figure out of their salary, not softened |
| Relevant to an Indian buyer by default | ₹ default, Indian digit grouping, Indian-typical loan terms |

## Non-Goals (and why)

- **Not modelling price appreciation.** It's the assumption most used to justify bad deals, and any number we pick is a guess we'd be lending authority to. The tool states plainly that appreciation is excluded and that betting on it is a choice the user should make knowingly.
- **Not modelling income tax, deductions, or depreciation.** Jurisdiction-specific and changes yearly; would double the inputs for a first-filter tool.
- **Not pulling live listing data.** Manual entry keeps it zero-dependency and private.
- **Not multi-property comparison.** One property, one answer. Comparison is a v3 question.
- **Not a recommendation engine.** It shows the user their own numbers. It does not tell them to buy.

## User Stories

- As someone being shown flats, I want to know what this property would cost me *each month* so I can tell whether I can actually afford it.
- As someone who doesn't know these terms, I want each one explained where I meet it, so I don't have to go and google mid-decision.
- As someone with a fixed amount saved, I want to know the total cash I need upfront, because that's the number that decides whether this is possible at all.
- As someone whose rent assumption may be optimistic, I want to know the rent at which this breaks even, so I know how much room I have before I'm subsidising it.

## Requirements

### Shipped — P0
- Ten inputs covering price, financing, rent and all running costs
- Four headline figures: monthly cash flow, rental yield, return on cash, cash needed upfront
- Plain-language verdict that names the actual rupee figure and what it means for the user's salary
- Monthly statement showing where every rupee of rent goes
- Break-even rent
- Tap-to-explain annotations on every piece of jargon, plus a standing glossary
- ₹/$ toggle, each with locale-appropriate defaults, ranges and digit grouping
- 30-year projection of ownership share vs. cumulative cash
- Works on a phone; no login, no backend, nothing leaves the browser

### Deliberately cut from v2
- **Deal score out of 10.** A single score invites the user to stop thinking. The verdict sentence already carries the judgement, with the reasoning attached.
- **Hover tooltips.** Tap-to-open instead — hover doesn't exist on the phone most of these users will be on.

### v3 candidates
- Compare two properties side by side
- Rent-vs-buy comparison (likely the more common real question for this user)
- Shareable link that encodes the inputs, so a user can send a deal to a parent or friend

## Success Metrics

**Leading:** user interacts with at least one term annotation in a session — the signal that the teaching layer is being used rather than ignored. Session reaches the break-even line without abandoning.

**Lagging:** user can correctly explain what rental yield means a week later. (The real goal is a better-informed buyer, not a completed calculation.)

## Open Questions

- **(Content)** Should the tool say anything about *typical* yield ranges? It would help a beginner calibrate "is 2.8% bad?" — but any benchmark we publish becomes advice, and markets differ enough that a wrong anchor is worse than none.
- **(Scope)** Rent-vs-buy may be the question this user actually has. Is the rental-investment framing solving the second-most-important problem?
