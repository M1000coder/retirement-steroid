# 🌅 Retirement Steroid

**Savings growth, pension gaps and withdrawals made visible.**

Built for anyone planning long-term savings: twelve calculators with real, standard formulas and live results, favourites, copyable summaries and JSON import/export — plus a local **Savings goals** board to track the real thing. One file, entirely in your browser: the number you need now, without another account or subscription.

![Retirement Steroid](assets/hero.svg)

## Proof it calculates, not decorates

Every tool is a named formula over the fields you see — no hidden constants, no invented scores. With the starting values:

- Future value of savings: Saved now (€) = 25000, Annual return (%) = 5, Years = 25 → **84,658.87 €**
- Monthly saving to goal: Goal (€) = 300000, Annual return (%) = 5, Years = 25 → **503.77 €/month**
- Pension income gap: Target income (€/month) = 2400, Expected pension (€/month) = 1650 → **750.00 €/month**

The test suite re-runs all 12 formulas, checks each result is finite and moves when its inputs move, and verifies the app has no external requests:

```bash
node tests/test.js
```

## Try it in 30 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/retirement-steroid/

Pick a tool, type your numbers, read the result. Add entries to the Savings goals board; everything is remembered on this device only, and Export JSON backs it up.

## The 12 tools

- **Future value of savings** (€)
- **Monthly saving to goal** (€/month)
- **Pension income gap** (€/month)
- **Years to reach goal** (years)
- **Withdrawal guide (4%)** (€/year)
- **Pot needed for income** (€)
- **Inflation-adjusted value** (€)
- **Replacement rate** (%)
- **Employer match value** (€/year)
- **Years pot can fund** (years)
- **Savings rate** (%)
- **Compound growth added** (€)

## Honest limits

- Illustrative projections with constant returns, not financial advice and not a guarantee. Inflation, taxes, fees and market swings change outcomes; consider regulated advice for pension and investment decisions.
- Local-first means no shared multi-user sync and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load.
