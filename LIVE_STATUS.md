# Live Paper-Trading Status

_Auto-updated by `scripts/alpaca_paper_trade.py` -- last run 2026-11-27._

**Status page; results are early and statistically weak.** Per [PAPER_TRADING_PROTOCOL.md](PAPER_TRADING_PROTOCOL.md), a minimum 3-month evaluation window was pre-committed before any Sharpe/P&L number here would be statistically meaningful -- showing one earlier would just be noise dressed up as a result. This page shows the system is genuinely running against a live Alpaca paper account, nothing more, until that window closes.

- **Days into evaluation window**: 97 / 90 (0 remaining before a go/no-go is even eligible)
- **Account equity**: $97,943.19

## Open positions

| symbol | side | qty | market value |
|---|---|---|---|
| JBLU | short | -1357 | $-5,107.75 |
| KO | long | 60.608488612 | $5,863.27 |
| LUV | long | 114.07395429 | $5,254.25 |
| PEP | short | -41 | $-5,911.79 |

## Per-pair status

| pair | position | z_entry | z_exit |
|---|---|---|---|
| V / MA | flat | 1.0 | 0.5 |
| KO / PEP | short spread | 1.0 | 0.25 |
| UNP / CSX | flat | 1.5 | 0.5 |
| LUV / JBLU | short spread | 1.5 | 0.5 |

## Performance (from actual broker fills)

67 trading days from 2026-08-24; Sharpe is annualized (x sqrt 252) on a short sample, so treat it as descriptive, not significant.

| | total $ | ann. Sharpe | daily vol |
|---|---|---|---|
| V / MA | $-63 | -0.73 | 0.02% |
| KO / PEP | $234 | 1.15 | 0.05% |
| UNP / CSX | $135 | 1.61 | 0.02% |
| LUV / JBLU | $-2,324 | -3.88 | 0.14% |
| Combined (all 4) | $-2,017 | -3.19 | 0.15% |
| Combined (ex LUV/JBLU) | $307 | 1.41 | 0.05% |

### vs S&P 500 (SPY), same window

| | return | ann. Sharpe | corr w/ SPY | beta |
|---|---|---|---|---|
| SPY | -5.9% | -1.10 | | |
| Combined (all 4) | -2.02% | -3.19 | 0.10 | 0.01 |
| Combined (ex LUV/JBLU) | +0.31% | 1.41 | 0.13 | 0.01 |
