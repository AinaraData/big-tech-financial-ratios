# Big Tech Financial Ratios

## Executive Summary

A quick comparative read of balance sheet health and profitability across four large-cap tech companies, built as a leaner companion to the Financial Health Screening Funnel — same ratio methodology, side-by-side comparison instead of a pass/fail screen.

## Business Problem

Not every analysis needs a full screening funnel. Sometimes the desk just needs a fast side-by-side read of how comparable companies stack up, without setting hard pass/fail thresholds. This dashboard answers: how do four large-cap tech peers compare on liquidity, leverage, profitability, and debt coverage — and who's trading margin for growth versus who's carrying more leverage for less return?

## Data Source

Income statement and balance sheet data for GOOGL, META, AMZN, and TSLA, most recent fiscal year available, pulled live from the [Financial Modeling Prep API](https://financialmodelingprep.com) (free tier).

## Methodology

Identical ingestion pattern to the Financial Health Screening Funnel — full DAX and endpoint documentation in [`measures.dax`](./measures.dax). Power BI's Web connector pulls JSON directly from FMP, combined via Append Queries into `IncomeStatement_ALL` and `BalanceSheet_ALL`, related on `symbol` as many-to-many. The same four ratio measures (Current Ratio, Debt-to-Equity, Operating Margin, Interest Coverage) are reused unchanged from that project, pointed at a new set of tickers — the pipeline is reusable, not a one-off script rebuilt from scratch for each company set.

The one deliberate difference: no funnel, no thresholds. This project is a straight comparison, not a screen.

## Dashboard

![Dashboard overview](dashboard-overview.png)

- **Key Ratios by Company** — Current Ratio, Debt-to-Equity, Operating Margin, and Interest Coverage per ticker
- **Current Ratio by Ticker** — liquidity side by side
- **Leverage vs. Profitability** — Debt-to-Equity plotted against Operating Margin, a quick read on who's taking on more risk for less return

## Key Insights

- **META is the strongest all-around performer, but also the most leveraged.** Highest Operating Margin (41%) and a solid Current Ratio (2.60), paired with the highest Debt-to-Equity of the four (0.39) — real profitability, financed with more leverage than its peers.
- **TSLA stands apart on margin, not leverage.** Lowest Operating Margin by a wide gap (5%, versus 11–41% for the other three) despite carrying the least debt relative to equity (0.10) — a capital-intensive manufacturing model with structurally thinner margins than its software-heavy peers.
- **GOOGL carries almost no debt-service burden.** Interest Coverage of 217x dwarfs the other three, alongside the lowest Debt-to-Equity (0.14) — minimal leverage risk.
- **AMZN has the tightest liquidity of the group.** A Current Ratio of 1.05 sits barely above break-even, reflecting Amazon's inventory- and logistics-heavy operating model versus the asset-lighter balance sheets of GOOGL and META.

## Limitations & Next Steps

- Single point-in-time snapshot (latest fiscal year only), not a trend.
- Only four companies, all U.S. large-cap tech — no sector or size variation to compare against.

## Tools Used

Power BI Desktop · Power Query (Web/JSON connector) · DAX · Financial Modeling Prep API · GitHub
