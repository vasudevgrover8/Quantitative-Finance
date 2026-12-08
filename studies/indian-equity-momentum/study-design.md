# Indian equity momentum: study protocol

**Design specified · Implementation pending**. This page is the authoritative specification. Fixed rules below must be preserved; unresolved parameters must be recorded before performance is examined. No backtest or results are included in this setup.

## Calendar and information set

Use daily Indian cash equities in the existing selected ticker universe. Freeze and version the ticker list and input provenance when implementation begins. Define one common market-session calendar; a 63-session lag means calendar positions t and t−63, not 63 available rows for each ticker. Sort and validate unique ticker/date observations. Signals use only information available after the completed session t; never use the following open to determine eligibility or ranking.

## Formation and execution

1. On signal close t, calculate `100 × (adjusted_close[t] / adjusted_close[t−63] − 1)` for each eligible stock. Both endpoints must be finite and strictly positive. Do not silently replace a missing endpoint with another date. Additional history and tradability screens remain unresolved below.
2. Rank descending by this score, breaking ties by ascending canonical ticker order. Select the top 10 eligible stocks. If fewer than 10 qualify, select those available; unassigned slots remain cash and targets are not scaled above 10%.
3. Target 10% of portfolio value per selected stock, subject to available cash and actual transaction costs. Fill purchases at the next common session's adjusted open. A missing or invalid entry open leaves that intended allocation in cash for the cycle; do not backfill from rank 11 or retry on a later day.
4. Count the entry session as holding session 1. After the 50th market-session close, re-rank using that completed close and rebalance at the following session's adjusted open. Repeat this fixed schedule. A continuing selection can remain invested; account only for trades needed to reach the chosen rebalance targets.
5. Apply costs to actual purchases and sales, including target adjustments; do not charge fictitious liquidation/re-entry costs on unchanged exposure. Record numerical costs and the allocation/rounding policy before examining performance. Prevent borrowing or cash overspend when funding trades and costs.
6. If a required exit cannot execute, retain and flag the exposure. Do not fabricate an exit, write it to zero, or erase it from holdings. Record the unresolved-exit valuation, retry, cash-priority, and terminal-treatment policies before publishing performance.

Adjusted opens are simulated execution proxies, not observed executable quotes. Daily bars cannot establish market impact, queue position, or actual fills.

## Benchmark and accounting

Form an equal-weight portfolio of the same signal-date eligible universe on the same dates, with consistent execution and cost assumptions. Missing benchmark entries retain their intended weights as cash. Use the same session count, cash conventions, unresolved-exit policies, and reporting horizon as the strategy. Index columns in the CSV are context, not substitutes for this benchmark.

Keep a transaction ledger, holdings, cash, costs, flags, and marked portfolio value. Reconcile value changes to positions and cash. Document how adjusted prices and dividend fields are used so distributions are not counted twice. Report net and gross returns, benchmark-relative returns, drawdown, turnover, exposure, and unresolved observations when implementation exists.

## Follow-up timing test

On each ranking date, compare stocks with similar 63-session returns. Define final five-session return as `100 × (adjusted_close[t] / adjusted_close[t−5] − 1)`. Examine its association with subsequent return, maximum upside excursion, and maximum downside excursion from the next-session adjusted entry open over the same 50-session horizon. Valid adjusted highs/lows can describe excursions, but do not imply executable intraday exits. Report return and both excursion distributions together, including cases with greater upside and greater downside.

Specify matching bins/tolerances or regression controls, the eligible analysis sample, missing-observation handling, dependence-aware uncertainty, and multiple-comparison policy before testing. Same-date comparisons avoid conflating formation-date market conditions with signal timing. Do not tune a trading filter from the follow-up and call it the unchanged baseline.

## Evaluation and unresolved decisions

Reserve a later chronological evaluation period and record the split before reviewing results. Keep development and evaluation dates distinct; account for overlapping 50-session outcome windows at the boundary. No dates or numerical costs have yet been selected.

The implementation specification must record these remaining choices before a performance run:

- Exact market calendar source, date range, initial signal date, ticker-list version, ticker normalization, and extra eligibility screens beyond valid endpoints.
- Numerical brokerage, taxes/fees, spread/slippage assumptions, cash return, initial capital, fractional versus whole shares, valuation timing for sizing, rounding, and trade funding priority. Do not assume cost-free trading.
- Continuing-position target adjustment rules when an open is absent, stale-price marks, unresolved exit retries and valuation, corporate-action accounting, and end-of-sample handling. Retained exposure must remain visible in every variant.
- Benchmark weight normalization when eligibility changes; initial weights are equal across eligible names, with unfilled weights held in cash.
- Exact chronological split, overlap treatment, follow-up matching and excursion definitions, statistical inference, and predeclared sensitivity analyses.

These are explicit design decisions pending implementation, not licenses to select assumptions after seeing performance.

## Code and artifact ownership

Study-specific ranking, entry-timing analysis, configuration, and reproduction instructions belong under `studies/indian-equity-momentum/`. Reusable calendar, data-validation, and portfolio-accounting code belongs under `src/quant_research/` when implementation begins. Regression tests belong under `tests/` when corresponding code exists. Published figures and summary tables belong with the study that produced them. Raw data and large generated outputs stay outside version control.

[Investment hypothesis](README.md) · [Data documentation](../../data/indian-equities/README.md) · [Research programme](../../research-programme/README.md)
