# Phase 01 — Equity data and backtesting

## Central question

Can the data and simulator reproduce the stated trading rules without hidden look-ahead?

## Methods

Validate session keys, adjustments, missingness, corporate actions, and ledger accounting. For a selected ticker with no next-session open, verify its 10% intended entry stays cash for the entire cycle; do not substitute the next available row or rank 11. Check separately that a missing exit retains flagged exposure.

## Required inputs

External daily OHLCV, action/repair fields, selected tickers, common calendar, and specified costs.

## Expected evidence or deliverable

A data-quality report and reconciled simulator with regression checks for missing entries, retained exits, turnover costs, and continuing holdings.

Status: Supports the first study; implementation pending.

[Programme index](../README.md) · [Portfolio home](../../README.md) · [First study](../../studies/indian-equity-momentum/README.md) · [Protocol](../../studies/indian-equity-momentum/study-design.md) · [Data](../../data/indian-equities/README.md) · [Previous phase](../00-research-design/README.md) · [Next phase](../02-cross-sectional-momentum/README.md)
