# Live Paper-Trading Status

_Auto-updated by `scripts/alpaca_paper_trade.py` -- last run 2026-12-02._

**Status page; results are early and statistically weak.** Per [PAPER_TRADING_PROTOCOL.md](PAPER_TRADING_PROTOCOL.md), a minimum 3-month evaluation window was pre-committed before any Sharpe/P&L number here would be statistically meaningful -- showing one earlier would just be noise dressed up as a result. This page shows the system is genuinely running against a live Alpaca paper account, nothing more, until that window closes.

- **Days into evaluation window**: 102 / 90 (0 remaining before a go/no-go is even eligible)
- **Account equity**: $97,855.18

## Open positions

| symbol | side | qty | market value |
|---|---|---|---|
| JBLU | short | -1357 | $-5,156.60 |
| KO | long | 60.608488612 | $5,762.16 |
| LUV | long | 114.07395429 | $5,267.94 |
| PEP | short | -41 | $-5,863.41 |

## Per-pair status

| pair | position | z_entry | z_exit |
|---|---|---|---|
| V / MA | flat | 1.0 | 0.5 |
| KO / PEP | short spread | 1.0 | 0.25 |
| UNP / CSX | flat | 1.5 | 0.5 |
| LUV / JBLU | short spread | 1.5 | 0.5 |

## Performance (from actual broker fills)

70 trading days from 2026-08-24; Sharpe is annualized (x sqrt 252) on a short sample, so treat it as descriptive, not significant.

| | total $ | ann. Sharpe | daily vol |
|---|---|---|---|
| V / MA | $-63 | -0.72 | 0.02% |
| KO / PEP | $124 | 0.56 | 0.05% |
| UNP / CSX | $135 | 1.64 | 0.02% |
| LUV / JBLU | $-2,323 | -3.76 | 0.14% |
| Combined (all 4) | $-2,126 | -3.23 | 0.15% |
| Combined (ex LUV/JBLU) | $197 | 0.85 | 0.05% |

### vs S&P 500 (SPY), same window

| | return | ann. Sharpe | corr w/ SPY | beta |
|---|---|---|---|---|
| SPY | -3.0% | -0.47 | | |
| Combined (all 4) | -2.13% | -3.23 | 0.09 | 0.01 |
| Combined (ex LUV/JBLU) | +0.20% | 0.85 | 0.07 | 0.00 |
