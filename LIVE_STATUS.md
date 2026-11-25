# Live Paper-Trading Status

_Auto-updated by `scripts/alpaca_paper_trade.py` -- last run 2026-11-25._

**Status page; results are early and statistically weak.** Per [PAPER_TRADING_PROTOCOL.md](PAPER_TRADING_PROTOCOL.md), a minimum 3-month evaluation window was pre-committed before any Sharpe/P&L number here would be statistically meaningful -- showing one earlier would just be noise dressed up as a result. This page shows the system is genuinely running against a live Alpaca paper account, nothing more, until that window closes.

- **Days into evaluation window**: 95 / 90 (0 remaining before a go/no-go is even eligible)
- **Account equity**: $97,998.65

## Open positions

| symbol | side | qty | market value |
|---|---|---|---|
| KO | long | 60.608488612 | $5,961.45 |
| PEP | short | -41 | $-5,928.60 |

## Per-pair status

| pair | position | z_entry | z_exit |
|---|---|---|---|
| V / MA | flat | 1.0 | 0.5 |
| KO / PEP | short spread | 1.0 | 0.25 |
| UNP / CSX | flat | 1.5 | 0.5 |
| LUV / JBLU | flat | 1.5 | 0.5 |

## Performance (from actual broker fills)

66 trading days from 2026-08-24; Sharpe is annualized (x sqrt 252) on a short sample, so treat it as descriptive, not significant.

| | total $ | ann. Sharpe | daily vol |
|---|---|---|---|
| V / MA | $-63 | -0.74 | 0.02% |
| KO / PEP | $287 | 1.43 | 0.05% |
| UNP / CSX | $135 | 1.63 | 0.02% |
| LUV / JBLU | $-2,324 | -3.91 | 0.14% |
| Combined (all 4) | $-1,964 | -3.13 | 0.15% |
| Combined (ex LUV/JBLU) | $360 | 1.69 | 0.05% |

### vs S&P 500 (SPY), same window

| | return | ann. Sharpe | corr w/ SPY | beta |
|---|---|---|---|---|
| SPY | -5.6% | -1.06 | | |
| Combined (all 4) | -1.96% | -3.13 | 0.10 | 0.01 |
| Combined (ex LUV/JBLU) | +0.36% | 1.69 | 0.13 | 0.01 |
