# Wealth Planner

**Tax · Stocks · Retirement** — a self-help planning web app for high earners. It runs in any modern browser on desktop or phone (add it to your home screen for an app-like experience). Everything is in one self-contained `index.html` with no build step and no server.

## Features

- **Profile** – income, filing status, contributions, account balances and retirement goals. Saved only in your browser's `localStorage`.
- **Taxes** – marginal rates for ordinary income, short-term and long-term gains (including the 3.8% NIIT and state tax), strategies ranked by estimated annual savings (401(k), backdoor and mega-backdoor Roth, HSA, tax-loss harvesting, long-term holding, donating appreciated stock / DAF, munis, asset location, real estate / Opportunity Zones), an ST-vs-LT gain calculator, an after-tax yield comparison for income investments, and a diversified mix by risk tolerance with tax-smart account placement.
- **Stocks** – enter holdings and flag headwinds to get Hold / Trim / Sell / Harvest / Wait signals with tax impact, holding period and concentration; a growth screener scores buy candidates on growth, PEG, margins and leverage.
- **Retirement** – projected balances by account, a milestone timeline (catch-up at 50, rule of 55, 59½, 60–63 super catch-up, Medicare, FRA, age 70, RMDs), Social Security claim-age comparison, bracket-fill vs. conventional withdrawal strategies with Roth conversions, and a year-by-year withdrawal table.
- **Action plan** – a dated to-do list you can copy as text.

## Figures used (tax year 2027)

- Federal brackets, standard deduction and long-term capital-gains thresholds from the IRS 2027 inflation adjustments.
- 401(k) deferral $25,500; catch-up $8,500 (50+) or $11,750 (ages 60–63); Roth catch-up required if prior-year FICA wages exceed $155,000.
- IRA $7,500 (+$1,100 at 50+); Roth IRA phase-out $158k–$173k single, $250k–$260k joint.
- Social Security wage base $192,300.

Update the constants near the top of the `<script>` block in `index.html` each year.

## Run it

Open `index.html` in a browser, or host it on any static host (for example GitHub Pages: *Settings → Pages → Deploy from branch → main / root*).

## Disclaimer

Educational planning tool only. Not tax, legal or investment advice. Projections are simplified estimates in today's dollars. Confirm decisions with a CPA or fiduciary advisor.
