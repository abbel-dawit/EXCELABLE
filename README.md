# ⚡ Excelable — Financial Calculator Suite

**Version 1.0 · Developed by Abbel D. · MIT License**

A free, open-source, offline-first financial calculator web app. 10 professional calculators running entirely in your browser — no server, no sign-up, no data collection, no cost.

---

## Table of Contents

1. [Overview](#overview)
2. [Getting Started](#getting-started)
3. [Calculator Reference](#calculator-reference)
   - [Loan Calculator](#loan-calculator)
   - [Investment Returns](#investment-returns)
   - [Savings Planner](#savings-planner)
   - [Budget Tracker](#budget-tracker)
   - [NPV & IRR](#npv--irr)
   - [Depreciation](#depreciation)
   - [Break-Even Analysis](#break-even-analysis)
   - [Currency & Inflation](#currency--inflation)
   - [Retirement / FIRE](#retirement--fire-planner)
   - [Ratio Analyzer](#ratio-analyzer)
4. [Formula Reference](#formula-reference)
5. [Design System](#design-system)
6. [Technical Architecture](#technical-architecture)
7. [Known Limitations](#known-limitations)
8. [License](#license)

---

## Overview

Excelable is a two-page web application:

| File | Purpose |
|------|---------|
| `index.html` | Homepage — features overview, calculator index, "Try Free Now" CTA |
| `app.html` | Full calculator app — 10 calculators, live charts, responsive sidebar navigation (collapses to a drawer on tablet/mobile) |
| `README.md` | This file |

**Design philosophy:** The app replicates the spreadsheet experience of a color-coded Excel workbook in the browser. Blue fields are inputs. Green fields are results. Charts update the moment you change a value.

---

## Getting Started

### Option 1 — Open directly
Double-click `index.html` in any file manager. It opens in your default browser. Click **Try Free Now** to go to `app.html`.

### Option 2 — Local server (recommended for development)
```bash
# Python 3
python -m http.server 8080

# Node.js (npx)
npx serve .

# Then open: http://localhost:8080
```

### Option 3 — Deploy anywhere
Drop both HTML files into any static hosting service (GitHub Pages, Netlify, Vercel, Cloudflare Pages). No build step. No dependencies to install.

### Requirements
- Any modern browser: Chrome 90+, Firefox 88+, Safari 14+, Edge 90+
- Internet connection on first load (Google Fonts + Chart.js CDN)
- Once loaded: **fully offline** — all calculations run in JS, no server calls
- **Responsive** — adapts to phones, tablets, and desktops; no separate mobile build

---

## Calculator Reference

### Loan Calculator

**What it does:** Calculates fixed-rate mortgage and auto loan payments, total interest cost, and generates a 24-month amortization schedule with a full-term balance chart.

**Inputs:**

| Field | Description | Example |
|-------|-------------|---------|
| Home Price ($) | Total purchase price | 500,000 |
| Down Payment ($) | Upfront cash | 100,000 |
| Annual Interest Rate (%) | Mortgage rate | 6.5 |
| Loan Term (Years) | Repayment period | 30 |

**Key outputs:**
- **Monthly Payment** — the fixed payment using PMT formula
- **Total Interest** — total interest cost over the loan life
- **Interest Ratio** — total interest ÷ loan amount (shows the true cost of borrowing)
- **Amortization table** — month-by-month breakdown of principal vs interest

**Formulas used:**
```
Monthly Rate (r)    = Annual Rate / 12
PMT                 = P × [r(1+r)ⁿ] / [(1+r)ⁿ − 1]
Monthly Interest    = Opening Balance × r
Monthly Principal   = Payment − Interest
Closing Balance     = Opening Balance − Principal
```

**How to read the chart:** The line shows remaining loan balance by year. The steep downward curve near the end (vs the slow start) illustrates how most early payments go to interest — a key insight for deciding whether to make extra principal payments early.

---

### Investment Returns

**What it does:** Calculates simple ROI, annualized CAGR, the Rule of 72 doubling estimate, and builds a 10-year compound interest growth table with chart.

**Inputs:**

| Field | Description |
|-------|-------------|
| Initial Investment | Starting capital |
| Final Value | Ending portfolio value |
| Period (Years) | Holding period |
| Annual Rate (%) | Rate for compound table |
| Starting ($) | Starting amount for compound table |

**Key outputs:**
- **Simple ROI** — total return as a percentage, ignoring time
- **CAGR** — annualized return accounting for compounding
- **Rule of 72** — approximate years to double at that rate (72 ÷ rate)

**Formulas:**
```
Simple ROI  = (Final − Initial) / Initial
CAGR        = (Final / Initial)^(1/Years) − 1
Rule of 72  = 72 / (Rate × 100)
Compound FV = PV × (1 + r)^n
```

**Tip:** CAGR is almost always lower than simple ROI for multi-year periods. CAGR is the number used by fund managers to compare performance.

---

### Savings Planner

**What it does:** Projects future savings value with regular contributions, calculates how long to reach a goal, and shows a 15-year growth chart splitting contributions from interest earned.

**Inputs:**

| Field | Description |
|-------|-------------|
| Monthly Contribution | Regular deposit amount |
| Annual Interest Rate (%) | Expected return / savings rate |
| Years to Save | Investment horizon |
| Initial Deposit | Starting lump sum |
| Savings Goal | Target balance |
| Current Savings | What you already have |

**Key outputs:**
- **Future Value** — total accumulated balance
- **Total Interest Earned** — profit from compounding (Future Value − Total Contributed)
- **Months to Goal** — how long at current contribution rate
- **Monthly Needed (5yr / 10yr)** — required monthly contribution to hit goal in 5 or 10 years

**Formulas:**
```
Future Value    = PMT × [(1+r)ⁿ − 1] / r  +  PV × (1+r)ⁿ
Months to Goal  = ln[(FV×r + PMT) / (PV×r + PMT)] / ln(1+r)
Monthly Needed  = [FV − PV×(1+r)ⁿ] × r / [(1+r)ⁿ − 1]
```
where r = monthly rate, n = total months, PMT = monthly contribution, PV = present value.

**Chart:** The bar chart shows two datasets — total balance vs. contributions only. The gap between them is interest earned. A wide gap = compounding is doing heavy lifting.

---

### Budget Tracker

**What it does:** Tracks monthly income and 10 expense categories, calculates key financial health ratios, and shows an expense breakdown doughnut chart.

**Income sources:** Primary salary, secondary income, investment income, other.

**Expense categories:** Housing/rent, utilities, groceries, transportation, insurance, entertainment, dining out, healthcare, savings/401k, other.

**Key ratios:**

| Ratio | Formula | Guideline |
|-------|---------|-----------|
| Savings Rate | Net Cash Flow / Total Income | Target: > 20% |
| Housing Ratio | Housing / Total Income | Target: < 28–30% |
| Expense Ratio | Total Expenses / Total Income | Target: < 80% |

**Interpretation:**
- **Savings Rate > 20%** — on track for financial independence
- **Housing Ratio > 30%** — housing-cost burdened; consider downsizing or increasing income
- **Negative Net Cash Flow** — spending exceeds income; budget review needed

---

### NPV & IRR

**What it does:** Evaluates whether a business investment or project creates value by discounting future cash flows and computing Net Present Value, Internal Rate of Return, and Profitability Index.

**Inputs:**

| Field | Description |
|-------|-------------|
| Discount Rate / WACC (%) | Required rate of return or cost of capital |
| Initial Investment ($) | Upfront cash outlay (Year 0) |
| Years 1–8 Cash Flows | Expected annual cash inflows |

**Key outputs:**
- **NPV** — sum of discounted future flows minus initial investment. **Positive = value-creating.**
- **IRR** — the rate at which NPV = 0. If IRR > discount rate, accept the project.
- **Profitability Index** — PV of future flows ÷ investment. > 1.0 = worthwhile.

**Formulas:**
```
NPV     = Σ [CFₜ / (1 + r)ᵗ] − Initial Investment
IRR     = rate where NPV = 0 (solved numerically)
PI      = Σ PV(future flows) / Initial Investment
```

**Decision rules:**
- NPV > 0 → Accept
- IRR > Discount Rate → Accept
- PI > 1.0 → Accept
- When rules conflict, **NPV is the tiebreaker** (it measures absolute value creation)

**Technical note:** IRR is computed using Newton-Raphson iteration (up to 1,000 passes). The algorithm can fail to converge for non-conventional cash flow patterns (multiple sign changes). In those cases "N/A" is shown.

---

### Depreciation

**What it does:** Calculates three standard depreciation methods over 10 years and charts how book value declines under each method.

**Methods:**

| Method | Description | Best for |
|--------|-------------|----------|
| Straight-Line (SL) | Equal annual deduction | Simplicity, buildings |
| Declining Balance (DB) | Fixed % of remaining book value | Accelerated, tax planning |
| Double-Declining (DDB) | 2× SL rate on book value | Most aggressive front-loading |

**Formulas:**
```
SL Annual Dep    = (Cost − Salvage) / Useful Life
SL Book Value    = Cost − (Year × SL Annual Dep), floored at Salvage

DB Rate          = 1 − (Salvage / Cost)^(1 / Life)
DB Annual Dep    = Book Value × DB Rate
DB Book Value    = Prior Book Value − Current DB Dep

DDB Annual Dep   = max(2/Life × Book Value, (Book Value − Salvage) / Remaining Years)
DDB Book Value   = Prior Book Value − Current DDB Dep
```

**DDB switch logic:** In the year where (Book Value − Salvage) / Remaining Years exceeds the DDB amount, the calculator switches to straight-line to ensure the book value hits exactly the salvage value at end of useful life. This mirrors how DDB is applied in practice and in Excel's `DDB()` function.

**Chart interpretation:** All three curves converge at salvage value by the end of useful life. The steeper the early decline, the more front-loaded the depreciation is — which reduces taxable income in early years.

---

### Break-Even Analysis

**What it does:** Finds the minimum sales volume to cover all costs, calculates contribution margin ratios, and generates a sensitivity chart showing revenue, costs, and profit at different volumes.

**Inputs:**

| Field | Description | Example |
|-------|-------------|---------|
| Selling Price per Unit | Revenue per unit | $50 |
| Variable Cost per Unit | Direct cost per unit | $30 |
| Total Fixed Costs | Period costs (rent, salaries) | $20,000 |
| Target Profit | Desired profit above break-even | $10,000 |

**Key outputs:**
- **Contribution Margin (CM)** — profit per unit after variable costs
- **CM Ratio** — % of each sale dollar that covers fixed costs
- **Break-Even Units** — minimum units to avoid loss
- **Units for Target Profit** — units needed to hit your profit goal

**Formulas:**
```
CM              = Price − Variable Cost
CM Ratio        = CM / Price
Break-Even Units = Fixed Costs / CM
BE Revenue      = Fixed Costs / CM Ratio
Target Units    = (Fixed Costs + Target Profit) / CM
```

**Chart:** Shows three lines — Revenue, Total Costs, and Profit/Loss. The point where Revenue crosses Total Costs is the break-even point. The profit line crossing zero is the same point.

---

### Currency & Inflation

**What it does:** Converts currency amounts using a manual exchange rate and calculates how inflation erodes purchasing power over time, with a 15-year chart.

**Currency converter:**
```
Converted Amount = Input Amount × Exchange Rate
```
Enter the rate as "1 unit of source currency = X target currency." For example, to convert USD to EUR at 0.92, enter 0.92.

**Inflation calculator:**
```
Future Nominal Value  = PV × (1 + r)^n
Inflation Impact      = Future Value − Original Amount
Total Inflation %     = (Future − Original) / Original
```

**Reading the chart:**
- The **red rising line** = nominal future cost (what the same goods will cost)
- The **green flat dashed line** = today's purchasing power (fixed reference)
- The **gap between lines** = cumulative inflation erosion

A 3.5% inflation rate over 10 years means $10,000 today buys only ~$7,089 worth of goods in 10 years — the chart makes this visceral.

**Note:** Exchange rates must be entered manually. Excelable does not have a live data connection. Check [xe.com](https://xe.com) or your bank for current rates.

---

### Retirement / FIRE Planner

**What it does:** Calculates your FIRE (Financial Independence, Retire Early) target, projects your portfolio to retirement age, and estimates withdrawal capacity.

**The FIRE concept:** You are financially independent when your portfolio is large enough that a Safe Withdrawal Rate (SWR) covers your annual expenses indefinitely without depleting capital.

**Inputs:**

| Field | Description | Typical Value |
|-------|-------------|---------------|
| Current Age | Your age now | 30 |
| Target Retirement Age | When you want to stop working | 55–65 |
| Annual Expenses | What you'll spend per year in retirement | Varies |
| Safe Withdrawal Rate (%) | % of portfolio withdrawn annually | 3.5–4% |
| Expected Annual Return (%) | Portfolio growth rate | 6–8% |
| Current Savings | Your portfolio today | Varies |
| Annual Contribution | How much you add per year | Varies |

**Key outputs:**
- **FIRE Number** = Annual Expenses ÷ SWR (the nest egg target)
- **Projected Portfolio** = FV of current savings + contributions at expected return
- **Gap** = FIRE Number − Projected Portfolio (negative gap = you overshoot)
- **Monthly Withdrawal** = what you can spend per month without depleting portfolio

**Formulas:**
```
FIRE Number       = Annual Expenses / SWR
Projected FV      = PV×(1+r)ⁿ + PMT×[(1+r)ⁿ−1]/r
Annual Withdrawal = Portfolio × SWR
```

**The 4% rule** (Trinity Study, 1998): A 4% initial withdrawal rate, adjusted annually for inflation, has historically sustained a 30-year retirement with a >95% success rate for a 60/40 stock-bond portfolio. For longer retirements (40–50 years), many planners use 3–3.5%.

---

### Ratio Analyzer

**What it does:** Computes 15 standard financial ratios from balance sheet and income statement inputs, color-coded by category with benchmark comparisons.

**Categories and ratios:**

#### Liquidity (blue) — can the company pay short-term debts?
| Ratio | Formula | Guideline |
|-------|---------|-----------|
| Current Ratio | Current Assets / Current Liabilities | > 2.0 |
| Quick Ratio | (CA − Inventory) / CL | > 1.0 |
| Cash Ratio | Cash / CL | > 0.5 |

#### Solvency (red) — can the company survive long-term?
| Ratio | Formula | Guideline |
|-------|---------|-----------|
| Debt/Equity | Total Debt / Equity | < 1.0 |
| Debt/Assets | Total Debt / Total Assets | < 0.5 |
| Equity Multiplier | Total Assets / Equity | DuPont component |
| Interest Coverage | EBIT / Interest Expense | > 3.0 |

#### Profitability (green) — is the company making money?
| Ratio | Formula | Guideline |
|-------|---------|-----------|
| Gross Margin | (Revenue − COGS) / Revenue | Varies by industry |
| Net Margin | Net Income / Revenue | Varies by industry |
| ROA | Net Income / Total Assets | > 5% |
| ROE | Net Income / Equity | > 15% |

#### Efficiency (gold) — how well are assets being used?
| Ratio | Formula | Guideline |
|-------|---------|-----------|
| Asset Turnover | Revenue / Total Assets | > 1.0 |
| Receivables Turnover | Revenue / AR | Higher = faster collections |
| Payables Turnover | COGS / AP | Context-dependent |
| DSO (Days Sales Outstanding) | AR / (Revenue / 365) | < 45 days |

**DuPont breakdown:** ROE = Net Margin × Asset Turnover × Equity Multiplier. All three components are available in this calculator.

---

## Formula Reference

| Excel Function | JS Implementation | Used In |
|----------------|-------------------|---------|
| `PMT(r, n, pv)` | `P × r(1+r)ⁿ / [(1+r)ⁿ−1]` | Loan, Savings |
| `FV(r, n, pmt, pv)` | `pv(1+r)ⁿ + pmt[(1+r)ⁿ−1]/r` | Savings, Retirement |
| `NPER(r, pmt, pv, fv)` | `ln[(fv·r+pmt)/(pv·r+pmt)] / ln(1+r)` | Savings Goal |
| `NPV(r, cfs)` | `Σ CF_t / (1+r)^t` | NPV & IRR |
| `IRR(cfs)` | Newton-Raphson iteration | NPV & IRR |
| `SLN(cost, salv, life)` | `(cost−salv) / life` | Depreciation |
| `DB(cost, salv, life, y)` | `bv × [1−(salv/cost)^(1/life)]` | Depreciation |
| `DDB(cost, salv, life, y)` | `max(2/life × bv, sl_remaining)` | Depreciation |

---

## Design System

The app uses a consistent visual language matching the homepage:

| Element | Color | Meaning |
|---------|-------|---------|
| Blue input fields | `#1565c0` bg tint | Values you enter and control |
| Green result fields | `#10b981` bg tint | Auto-calculated outputs |
| Gold results | `#f5a623` | Key headline number per calculator |
| Red results | `#f87171` | Costs, losses, negative values |
| Navy backgrounds | `#0a0e1a / #111827` | Structural chrome |
| Grid overlay | `rgba(255,255,255,0.07)` | Subtle spreadsheet reference |

**Typography:**
- `Syne` — headings, brand, large numbers
- `DM Mono` — all financial values, inputs, labels, code
- `DM Sans` — body text, descriptions

**Charts** are rendered by [Chart.js 4.4.0](https://www.chartjs.org) from jsDelivr CDN. Chart colors follow the same palette — gold for key series, red/green for costs/gains.

### Responsive layout

Both pages adapt fluidly from large desktops down to small phones using CSS media queries. There is no separate mobile build; the only layout JavaScript is the menu toggle that opens and closes the app's sidebar drawer.

**Landing page (`index.html`):**

| Width | Layout |
|-------|--------|
| ≥ 981px | Two-column hero; 3-column feature & preview grids |
| ≤ 980px | Hero stacks to one column; feature/preview grids drop to 2 columns |
| ≤ 720px | Secondary nav links hide, leaving the brand + "Open App" |
| ≤ 640px | Everything single-column; stats wrap to 2×2; buttons go full-width; footer stacks and centers |
| ≤ 400px | Display type scales down further |

**Calculator app (`app.html`):**

| Width | Layout |
|-------|--------|
| ≥ 1025px | Persistent 210px sidebar; 3-column ratio grid |
| ≤ 1024px | Ratio grid drops to 2 columns |
| ≤ 820px | Sidebar collapses into a ☰ slide-in **drawer** with a tap-to-dismiss overlay; tapping a calculator navigates and closes it |
| ≤ 760px | All input/result grids become single column; top-bar calculator label is hidden; panel titles shrink |
| ≤ 480px | Inputs, labels, and result chips shrink for narrow phones |

Wide data tables (amortization, ratios) scroll horizontally inside their cards instead of overflowing the viewport, and the drawer animation respects `prefers-reduced-motion`.

---

## Technical Architecture

```
excelable/
├── index.html    # Homepage (pure HTML/CSS, no JS framework)
├── app.html      # Calculator app (HTML + vanilla JS + Chart.js)
└── README.md     # This file
```

**No build step. No npm. No framework. No backend.**

### How calculations work

Every calculator follows the same pattern:

1. User changes an `<input type="number">` field
2. The `oninput` handler fires synchronously
3. All values are read with `parseFloat()`
4. Math runs in vanilla JS using standard formulas
5. Results are written to the DOM with `textContent`
6. The Chart.js instance is destroyed and recreated with new data

### Chart lifecycle

```javascript
const charts = {};  // global registry

function makeChart(id, config) {
  if (charts[id]) charts[id].destroy();  // prevent canvas reuse error
  charts[id] = new Chart(document.getElementById(id), config);
}
```

Charts are only initialized when their panel is first activated (`switchTo(id)`) to avoid rendering invisible canvases.

### IRR algorithm

```javascript
function calcIRR(cashflows) {
  let r = 0.1;  // initial guess: 10%
  for (let i = 0; i < 1000; i++) {
    const npv  = Σ CF_t / (1+r)^t
    const dnpv = Σ −t × CF_t / (1+r)^(t+1)  // derivative
    if (|dnpv| < 1e-10) break;  // flat — won't converge
    const newR = r − npv / dnpv;
    r = newR < −0.99 ? r / 2 : newR;  // guard against negative rate explosion
  }
  return r;
}
```

### Panel switching

```javascript
function switchTo(id) {
  // hide all panels
  // show panel-{id}
  // mark nav-{id} as active
  // call calc function if available
}
```

The README panel uses `display: block/none` directly; calculator panels use `classList.toggle('active')` which is controlled by CSS `.panel.active { display: block }`.

---

## Known Limitations

| Issue | Detail |
|-------|--------|
| IRR non-convergence | Non-conventional cash flows (multiple sign changes) may show "N/A" |
| No data persistence | All inputs reset on page reload — browser session only |
| No export | Cannot export results to PDF or Excel from the app |
| Manual FX rates | Currency converter requires manual rate entry — no live data feed |
| Rounding | Final amortization payment may differ by a few cents due to floating-point |
| Fonts offline | Google Fonts require an internet connection; app works without them but uses system fonts |
| Chart.js CDN | Charts require jsDelivr CDN on first load; cached thereafter |

---

## Roadmap (v2 ideas)

- [ ] Local storage persistence of inputs
- [ ] PDF export of any calculator result
- [ ] Scenario comparison (run calc twice, compare side by side)
- [ ] Dark/light mode toggle
- [ ] Monte Carlo simulation for retirement planner
- [ ] Live FX rates via public API
- [ ] Shareable URLs with inputs encoded in query string

---

## License

MIT License

Copyright (c) 2024 Abbel D.

Permission is hereby granted, free of charge, to any person obtaining a copy of this software to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the software, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the software.

**THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND.**

---

*Excelable v1.0 — Built by Abbel D. — Free forever.*
