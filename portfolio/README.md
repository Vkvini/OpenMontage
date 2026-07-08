# The Cost Controller's Toolkit — Portfolio of Vinish V. Kumar

Three shippable, interactive finance products for hotel & club F&B operations,
designed and built end-to-end with **Claude Fable 5** (Anthropic's Claude 5-family
model). Each is a single self-contained HTML file — no install, no server, no
license. Open it in any browser and it runs; all data stays on the machine
(localStorage) and exports to CSV/JSON.

They productize ten years of hospitality finance practice in Dubai (Capital Club
DIFC, S Hotel Group, Citymax/Landmark, Roda Al Bustan) into tools an entire
F&B/finance team can operate.

| # | Product | File | One-line pitch |
|---|---------|------|----------------|
| 1 | **MenuForge** | `menuforge.html` | Recipe costing + Kasavana–Smith menu engineering + reprice simulator. Turns menu pricing from guesswork into engineered margin. |
| 2 | **CostGuard** | `costguard.html` | Theoretical-vs-actual variance, waste log, ABC analysis, par alerts. Catches leakage the P&L only shows 30 days too late. |
| 3 | **RevLens** | `revlens.html` | Daily revenue cockpit, trend decomposition, 3-method forecast, flash P&L what-if. Moves the controller from reporting the past to steering the future. |

Every product contains its own **Manual tab** with a 60-second demo script,
daily-use workflow, and audit-ready formulas.

---

## Why these three (the portfolio thesis)

A hotel finance team runs on three loops, and each product closes one:

1. **Pricing loop** — are menu prices engineered for margin? → **MenuForge**
   (mirrors my Capital Club result: −1.8% YOY beverage cost via cocktail repricing
   and dead-stock management).
2. **Control loop** — is consumption matching what sales justify? → **CostGuard**
   (mirrors my S Hotel Group result: food cost 32% → 28% through variance
   discipline and menu re-engineering).
3. **Revenue loop** — is the month landing where we promised? → **RevLens**
   (productizes the daily revenue reports with variance analysis I deliver to
   senior leadership).

The talking point: *"I didn't build demos. I productized my own track record —
using Claude Fable 5 as an engineering partner — so the next property gets the
system, not just the person."*

---

## Product 1 — MenuForge (Recipe Costing & Menu Engineering Studio)

**Daily process it improves:** recipe costing, menu pricing, menu review meetings.
**Saves cost by:** exposing yield-adjusted plate costs, Q-factor, and items over
target the moment an invoice price changes.
**Improves revenue by:** the menu engineering matrix (Stars/Plowhorses/Puzzles/Dogs)
and an elasticity-aware reprice simulator that quantifies every price move in
AED per month.

Key features:
- Ingredient master with **yield %** (usable fraction after trim/butchering) —
  costs are grossed up automatically, the classic silent margin killer made visible.
- Recipe cost cards with **Q-factor** (garnish/oil/seasoning allowance) and
  UAE **5% VAT stripping** before cost % is computed.
- Live dashboard: blended cost %, contribution ranking, auto-generated action queue.
- Kasavana–Smith matrix with thresholds computed from your own menu
  (70% popularity rule, weighted-average contribution margin).
- What-if simulator: price × ingredient cost × price-elasticity → monthly CM delta.
- CSV export of the full menu analysis (month-end pack ready), JSON dataset portability.

Demo data: a DIFC private-club menu — 16 items, 34 ingredients, realistic AED costs.

## Product 2 — CostGuard (Variance & Cost Control Command Center)

**Daily process it improves:** the daily flash cost report, storeroom variance
review, waste capture, count scheduling.
**Saves cost by:** ranking theoretical-vs-actual usage variance in AED so
investigation time goes where the leakage is; ABC analysis focuses counting on
the 20% of SKUs carrying 80% of value.
**Improves revenue analytics by:** separating explained variance (logged waste)
from unexplained (the real investigation), keeping cost-of-sales honest.

Key features:
- Inventory equation reconciliation: opening + purchases − closing vs POS-theoretical.
- Status thresholds (OK / WATCH / CRITICAL) with an AED floor so trivia never flags.
- Daily flash cost % line (food & beverage) against targets.
- Costed waste log by reason (spoilage, prep, over-production, breakage, comps).
- Pareto/ABC chart with count-schedule table; below-par reorder alerts.
- Variance report + waste log CSV exports; JSON dataset portability.

Demo data: 24 storeroom SKUs, one month of movement, 20 waste entries, 28-day
flash series.

## Product 3 — RevLens (Revenue Analytics & Forecast Cockpit)

**Daily process it improves:** the GM's morning revenue report, the weekly
revenue meeting, mid-month forecasting, promotion approvals.
**Saves cost by:** flash P&L simulation nets every proposal through cost of
sales — revenue-up-GP-down trades can't hide.
**Improves revenue analytics by:** decomposing "revenue is down" into weekday
shape, outlet mix, and average-check drift; projecting month-end three
transparent ways.

Key features:
- Cockpit: MTD vs budget pace, outlet contribution, cumulative gap chart.
- Trends: 12-week momentum, day-of-week shape (Dubai weekend pattern),
  average check by outlet.
- Forecast: 7-day moving average, exponential smoothing (adjustable α), and
  same-weekday average — all re-seasonalized by weekday index; projected
  month-end vs budget with needed-vs-current run-rate.
- What-If: price / covers / elasticity / cost-pts levers → trailing-30-day
  flash P&L (baseline vs scenario, line by line).
- Daily records editable in-app; CSV/JSON portability.

Demo data: 4 outlets × 82 days (Apr 1 – Jun 21, 2026) with weekend seasonality
and a June budget.

---

## How to run / demo

1. Open any of the three HTML files in a browser (double-click works — no server).
2. Everything is pre-loaded with realistic demo data; every chart is hoverable,
   every table editable.
3. Data autosaves to the browser. `Reset to demo data` (Data tab) restores the
   original dataset at any time.
4. Each app's **Manual tab** contains the 60-second interview demo script.

Suggested interview flow (5 minutes total):
1. MenuForge: change one ingredient price → whole menu reprices → matrix shifts.
2. CostGuard: variance chart → "this is tomorrow's spot-check list" → waste log.
3. RevLens: forecast method switch → what-if levers → GP impact.
4. Close: "All three were engineered with Claude Fable 5 — I can now build the
   tooling, not just operate it. That's the difference I bring to the team."

## Interview Q&A ammunition

- **"Where do the numbers come from?"** — Demo data is generated, deterministic,
  and realistic for a Dubai property; in production each app's data layer maps to
  the nightly feeds I've worked with for a decade (Opera, Micros, Jonas, FMC,
  FBM, XNPOS, Infor Sun).
- **"Why single HTML files?"** — Zero IT friction: no install approval, no
  hosting, no data leaving the property. It's the fastest path from idea to a
  tool a chef or GM will actually open.
- **"What did the AI do and what did you do?"** — I specified the finance logic,
  the thresholds, the workflows, and the audit conventions (yield adjustment,
  Q-factor, VAT stripping, AED variance floors, ABC breaks, re-seasonalized
  forecasts); Claude Fable 5 engineered the implementation with me iterating on
  correctness and design. That's the working model of a modern finance team:
  domain expert × frontier model.
- **"How is this different from Excel?"** — Same math, but interactive, guided,
  self-documenting, and impossible to break a formula by sorting a range. Excel
  stays the interchange format — every view exports CSV.

## Technical notes

- Vanilla HTML/CSS/JS, hand-rolled SVG charts, no external dependencies, no CDN
  calls — runs fully offline.
- Light & dark themes (system-aware + manual toggle); accessible focus states;
  colorblind-validated palette; tabular numerals for all figures.
- localStorage persistence with JSON import/export for portability between machines.
- Built and error-checked with Claude Fable 5: syntax-verified, headless-browser
  smoke-tested (every tab, slider, and theme toggle), and screenshot-reviewed.

---

*Vinish V. Kumar · Dubai, UAE · vlvini7@gmail.com · Engineered with Claude Fable 5, July 2026.*
