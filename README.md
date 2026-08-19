# Big Tech Financial Ratios

## Executive Summary

"Big Tech" gets treated as a single basket by a lot of investors, but Amazon, Google, Meta, and Tesla run genuinely different balance sheets and growth profiles underneath the label. This dashboard pulls live financial statement data via API, computes four standard health ratios plus year-over-year direction for each, and — on a second page — extrapolates each ticker's own historical revenue trend into three simple forward-looking scenarios.

## Business Problem

Before sizing a position across these four names, a generalist tech investor wants quick answers to:

- Which of the four is actually the most liquid and least leveraged right now — not just the biggest?
- Is each company's balance sheet getting healthier or riskier year over year, and by how much?
- How does leverage trade off against profitability across the group (Leverage vs. Profitability), and which direction did each company move in over the last year?
- If revenue keeps compounding at each company's own historical rate, how far apart do these four names drift over the next three years?

## Data Source

Income statement and balance sheet data for AMZN, GOOGL, META, and TSLA — 5 most recent fiscal years (FY2021–FY2025) — pulled live from the [Financial Modeling Prep API](https://financialmodelingprep.com) (free tier).

## Methodology

Full DAX documentation in [`measures.dax`](./measures.dax). A few decisions worth calling out:

**Live API ingestion via Power Query, not a database layer.** Power BI's native Web connector pulls JSON straight from FMP into Power Query — one call per ticker per statement type (8 calls total), combined into two unified tables (`BalanceSheet_ALL`, `IncomeStatement_ALL`) via `Table.Combine`, the Power Query equivalent of a SQL `UNION ALL`. The two combined tables relate on `[symbol]`.

**Fiscal-year handling via `ALLEXCEPT`.** Every ratio measure scopes to each ticker's own latest reported period rather than assuming a shared calendar year.

**Year-over-year change is metric-aware, not just a raw delta.** A "Prior Year" counterpart of each ratio feeds a colored ▲/▼ badge on the table, bar chart, and scatter. The color logic isn't uniform: a rising Current Ratio, Operating Margin, or Interest Coverage is colored green (improving), but a rising Debt to Equity is colored red — more leverage is worse, not better, so the same "up = green" rule would have been actively misleading there.

**Tables and charts are rendered as DAX-generated HTML/SVG, not native visuals.** Every "designed" visual — the ratios table, the bar chart, and the scatter — is a single DAX measure that returns a complete HTML/SVG string, bound to an HTML Content custom visual. This gives full control over typography, per-ticker accent colors, and the YoY badges that native visuals can't match at this level of customization — at the cost of the visual being read-only, so every one of them reacts to the ticker filter by dimming (not hiding) non-selected tickers, computed defensively with `ALL()` so the underlying numbers never break under an active filter.

**The scatter shows trajectory, not just a snapshot.** Each bubble on Leverage vs. Profitability carries a faded "ghost" dot at its prior-year position, connected by a dashed line to the current position — so a viewer can see which direction (and how far) each company moved on both axes in a single year, not just where it landed.

**Page 2's forecast is a transparent CAGR extrapolation, explicitly labeled as such.** There's no analyst forecast in this dataset, so page 2 computes each ticker's own historical revenue CAGR and projects three scenarios forward 3 years — base (CAGR), bull (CAGR + 5pp), bear (CAGR − 5pp, floored at −30%). The chart's own subtitle states plainly that this is an illustrative extrapolation, not a real forecast.

**Interactive ticker filters built in Deneb (Vega-Lite), not native slicers.** Page 1 uses a multi-select pill filter; page 2 uses a single-select version (since the forecast chart only makes sense for one ticker at a time), defaulting to AMZN if nothing is selected. Both read Deneb's `__selected__` field for their selected-state styling instead of the Vega-Lite selection param directly — the param resets on every cross-filter re-render, `__selected__` doesn't. Deneb filters are page-scoped, so the two selectors don't sync with each other.

**Model hygiene pass.** Power BI's relationship auto-detect had created 25 spurious relationships on load — mostly `fiscalYear` joins connecting unrelated per-ticker tables to each other (e.g. Amazon's balance sheet to Meta's income statement), plus one connecting two tables on a coincidentally-matching dollar figure. None of the model's measures relied on relationship propagation (all use explicit `CALCULATE`/`ALLEXCEPT` filters), so all 25 were removed, leaving only the one relationship the model actually needs.

## Dashboard

### Page 1 — Financial Ratios Comparison

![Financial Ratios Comparison](page1-financial-ratios.gif)

- **Key Ratios by Company** — Current Ratio, Debt to Equity, Interest Coverage, and Operating Margin per ticker, each with a YoY change badge
- **Current Ratio by Ticker** — bar chart sorted descending, each bar with its own YoY change badge
- **Leverage vs. Profitability** — Debt to Equity × Operating Margin scatter, bubble size = Total Assets, with a prior-year trajectory dot per ticker
- **Ticker filter** — multi-select pill filter, click to cross-filter the whole page

### Page 2 — Revenue Forecast

![Revenue Forecast](page2-revenue-forecast.gif)

- **Ticker selector** — single-select pill filter (one ticker at a time)
- **Revenue Forecast** — 5 years of actual revenue (2021–2025) plus base/bull/bear scenarios projected to 2028, each scenario's year-3 value and % change labeled directly on the chart

## Key Insights

- **Amazon is the largest of the four by assets ($818B) but the weakest on liquidity (Current Ratio 1.05)** — still above the conventional 1.0 threshold, but scale clearly doesn't translate into balance-sheet cushion here.
- **Google's Debt to Equity nearly doubled year over year (0.078 → 0.143, +82%)** — still the second-lowest leverage in the group, but the largest single-year leverage move of any of the four.
- **Google's Interest Coverage sits at 216.8x** — down from an extreme 448.1x the prior year, but even after that drop it's more than double Meta's 73.8x, the next-highest.
- **Meta has both the highest Operating Margin (41.4%) and rising leverage (Debt to Equity +43.8% YoY)** — the strongest profitability of the four paired with the most active balance-sheet trend to watch.
- **Tesla has the fastest 5-year revenue CAGR (15.2%) of the group, ahead of Meta (14.3%), Google (11.8%), and Amazon (11.1%)** — but also the lowest Operating Margin (4.6%) and the sharpest YoY margin decline (−36.6%), the clearest tension in the dataset between growth rate and profitability quality.
- **Tesla carries the lowest leverage of the four (Debt to Equity 0.10)**, the one metric where its fastest-growing, thinnest-margin profile is also the most conservatively financed.

## Limitations & Next Steps

- Limited to four companies; "Big Tech" has no strict membership definition, this basket was chosen for the exercise, not derived from an index.
- The four ratio measures reflect only the latest reported fiscal period (plus a single YoY comparison point) — a full multi-year trend view, like page 2 already does for revenue, doesn't yet exist for the ratios themselves.
- The page-2 forecast is a bare CAGR extrapolation with a fixed ±5pp band — it doesn't account for margin trajectory, capex cycles, competitive dynamics, or macro conditions, and says nothing about valuation.
- Deneb filters are page-scoped by design (a Vega-Lite/Power BI limitation, not a build choice) — selecting a ticker on page 1 doesn't carry over to page 2's selector.
- Next step: extend the forecast methodology beyond revenue (e.g. margin trajectory) and/or widen the ticker set to test whether these patterns are company-specific or sector-wide.

## Design & Tooling Note

All analytical DAX in this model — every ratio measure (current, and prior-year), the fiscal-year-safe `ALLEXCEPT` patterns, the metric-aware year-over-year delta logic, the Total Assets scale metric, and the CAGR-based revenue scenario math behind the forecast page — is original work. Claude Code was used only for the visual design layer: connected live to this Power BI file through the Power BI Modeling MCP server, it wrote and validated the DAX that renders each "designed" visual as HTML/SVG, plus the two Deneb (Vega-Lite) specs behind the ticker filters. Placing, sizing, and binding every visual on the report canvas — which the MCP connection cannot reach — was done by hand.

## Tools Used

Power BI Desktop · Power Query (Web/JSON connector) · DAX · Financial Modeling Prep API · Deneb (Vega-Lite) · HTML Content custom visual · Claude Code · Power BI Modeling MCP server · GitHub
