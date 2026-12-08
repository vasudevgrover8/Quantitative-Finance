# Indian equities: dataset and limitations

## Provenance and scope

The existing selected ticker universe is stored as local daily CSV histories outside this repository. The user reports that the downloader requested adjusted stock prices. The upstream provider, downloader version, download timestamp, exact adjustment policy, and ticker-list history have not been independently verified; capture them before implementation. Do not infer complete historical coverage from the presence of files.

Setup inspection on 2026-12-08 read the header and first four observations of `20MICRONS_NS.csv` only. The first observed date was 2008-10-06. This is a sample schema check, not a universe-wide audit or a verified common start date.

## Fields and permitted uses

| Fields | What they support and what needs care |
| --- | --- |
| `date`, `symbol` | Session and ticker keys; parse dates, validate uniqueness, and align to a common exchange calendar. Filename uses `_NS` while the sampled symbol is `20MICRONS.NS`. |
| `open`, `high`, `low`, `close` | Requested adjusted OHLC supports return signals, simulated next-open fills, and descriptive excursions, subject to adjustment verification. These are not bid/ask quotes. |
| `volume` | Reported activity; requires repair and missingness checks before any liquidity screen. |
| `dividends`, `stock splits`, `repaired?` | Corporate-action and repair context; establish semantics and avoid double-counting distributions already embedded in adjusted returns. |
| `sector`, `industry` | Download-time classifications; descriptive grouping only without point-in-time history. |
| `market_cap`, `market_cap_inr` | Download-time size snapshots repeated across historical rows; cannot establish historical size ranks or historical size-neutral returns. Verify currency and conversion semantics. |
| `pe_ratio`, `pb_ratio`, `roe`, `roa`, `debt_to_equity`, `current_ratio`, `quick_ratio` | Fundamental descriptors with unverified as-of dates; unsuitable for historical investment decisions without timestamped releases. |
| `profit_margins`, `operating_margins`, `ebitda_margins`, `payout_ratio`, `revenue_growth`, `enterprise_to_ebitda`, `enterprise_to_revenue` | Additional fundamentals; require point-in-time provenance before predictive use. |
| `NIFTY50`, `SENSEX`, `log_NIFTY50`, `log_SENSEX` | Market context; verify dates, total/price-return basis, and transforms. They do not implement the study benchmark. |
| `sector_index_name`, `sector_index_value` | Sector context; mapping and historical availability require validation. |
| `close_pct_change` | Supplied one-session change; recompute consistently from validated prices for research. |

The sampled rows show repeated market capitalisation, classifications, and fundamental values. They do not establish consistency across all files or dates.

## Historical and execution limitations

The fixed ticker list creates possible survivorship and selection bias, including missing delisted or failed names. Results would describe this selected universe, not an unbiased historical Indian equity opportunity set.

The user reports that some zero-volume observations were forward-filled. Such bars can masquerade as valid tradable sessions. Prices and volume alone cannot prove an order could execute; identify synthetic/stale observations before establishing tradability rules. This setup did not audit their frequency or location.

Adjusted opens are simulated fill proxies. Corporate-action adjustments may make them differ from contemporaneous cash prices. Daily OHLC cannot establish spreads, queue priority, intraday sequencing, impact, or achievable fills. Download-time sector and industry labels can introduce historical classification look-ahead. Repeated size snapshots invalidate historical size comparisons; snapshot fundamentals must not be treated as contemporaneous signals.

## Date alignment and implementation checks

Use one common market-session calendar and exact endpoint dates for 63-session signals and five-session timing returns. Do not treat each ticker's row count as the market calendar, forward-fill missing entry opens, or use a future observation to establish signal-date eligibility. Check duplicates, nonpositive prices, OHLC consistency, missing sessions, adjustment consistency, and flags during implementation. A missing next-session entry leaves its intended weight in cash; unresolved exits remain held and flagged under the protocol.

## Local usage

- CSV directory: `C:\Stock Price Predictor\stockno_data\historical`
- Existing Python environment: `C:\Stock Price Predictor\quantfirm`

Both are outside the repository. No histories were copied and no universe-wide audit was run during setup. Configure local paths when implementation begins; keep credentials and local overrides untracked.

[Study](../../studies/indian-equity-momentum/README.md) · [Authoritative protocol](../../studies/indian-equity-momentum/study-design.md) · [Data and backtesting phase](../../research-programme/01-equity-data-and-backtesting/README.md)
