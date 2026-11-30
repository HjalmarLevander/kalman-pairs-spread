# Live Paper-Trading Status

_Auto-updated by `scripts/alpaca_paper_trade.py` -- last run 2026-11-30._

**Status page; results are early and statistically weak.** Per [PAPER_TRADING_PROTOCOL.md](PAPER_TRADING_PROTOCOL.md), a minimum 3-month evaluation window was pre-committed before any Sharpe/P&L number here would be statistically meaningful -- showing one earlier would just be noise dressed up as a result. This page shows the system is genuinely running against a live Alpaca paper account, nothing more, until that window closes.

- **Days into evaluation window**: 100 / 90 (0 remaining before a go/no-go is even eligible)
- **Account equity**: $98,196.74

## Open positions

| symbol | side | qty | market value |
|---|---|---|---|
| JBLU | short | -1357 | $-4,982.23 |
| KO | long | 60.608488612 | $5,832.05 |
| LUV | long | 114.07395429 | $5,313.56 |
| PEP | short | -41 | $-5,811.75 |

## Per-pair status

| pair | position | z_entry | z_exit |
|---|---|---|---|
| V / MA | flat | 1.0 | 0.5 |
| KO / PEP | short spread | 1.0 | 0.25 |
| UNP / CSX | flat | 1.5 | 0.5 |
| LUV / JBLU | short spread | 1.5 | 0.5 |

## Performance (from actual broker fills)

68 trading days from 2026-08-24; Sharpe is annualized (x sqrt 252) on a short sample, so treat it as descriptive, not significant.

| | total $ | ann. Sharpe | daily vol |
|---|---|---|---|
| V / MA | $-63 | -0.73 | 0.02% |
| KO / PEP | $195 | 0.94 | 0.05% |
| UNP / CSX | $135 | 1.60 | 0.02% |
| LUV / JBLU | $-2,243 | -3.70 | 0.14% |
| Combined (all 4) | $-1,975 | -3.09 | 0.15% |
| Combined (ex LUV/JBLU) | $268 | 1.22 | 0.05% |

### vs S&P 500 (SPY), same window

| | return | ann. Sharpe | corr w/ SPY | beta |
|---|---|---|---|---|
| SPY | -4.4% | -0.77 | | |
| Combined (all 4) | -1.98% | -3.09 | 0.11 | 0.01 |
| Combined (ex LUV/JBLU) | +0.27% | 1.22 | 0.11 | 0.00 |
