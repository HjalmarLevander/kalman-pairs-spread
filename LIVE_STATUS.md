# Live Paper-Trading Status

_Auto-updated by `scripts/alpaca_paper_trade.py` -- last run 2026-11-24._

**Status page; results are early and statistically weak.** Per [PAPER_TRADING_PROTOCOL.md](PAPER_TRADING_PROTOCOL.md), a minimum 3-month evaluation window was pre-committed before any Sharpe/P&L number here would be statistically meaningful -- showing one earlier would just be noise dressed up as a result. This page shows the system is genuinely running against a live Alpaca paper account, nothing more, until that window closes.

- **Days into evaluation window**: 94 / 90 (0 remaining before a go/no-go is even eligible)
- **Account equity**: $98,034.34

## Open positions

| symbol | side | qty | market value |
|---|---|---|---|
| KO | long | 60.608488612 | $5,919.93 |
| PEP | short | -41 | $-5,851.52 |

## Per-pair status

| pair | position | z_entry | z_exit |
|---|---|---|---|
| V / MA | flat | 1.0 | 0.5 |
| KO / PEP | short spread | 1.0 | 0.25 |
| UNP / CSX | flat | 1.5 | 0.5 |
| LUV / JBLU | flat | 1.5 | 0.5 |

## Performance (from actual broker fills)

65 trading days from 2026-08-24; Sharpe is annualized (x sqrt 252) on a short sample, so treat it as descriptive, not significant.

| | total $ | ann. Sharpe | daily vol |
|---|---|---|---|
| V / MA | $-63 | -0.74 | 0.02% |
| KO / PEP | $279 | 1.40 | 0.05% |
| UNP / CSX | $135 | 1.64 | 0.02% |
| LUV / JBLU | $-2,324 | -3.95 | 0.14% |
| Combined (all 4) | $-1,972 | -3.17 | 0.15% |
| Combined (ex LUV/JBLU) | $352 | 1.66 | 0.05% |

### vs S&P 500 (SPY), same window

| | return | ann. Sharpe | corr w/ SPY | beta |
|---|---|---|---|---|
| SPY | -5.2% | -0.97 | | |
| Combined (all 4) | -1.97% | -3.17 | 0.10 | 0.01 |
| Combined (ex LUV/JBLU) | +0.35% | 1.66 | 0.13 | 0.01 |
