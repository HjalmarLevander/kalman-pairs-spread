# Live Paper-Trading Status

_Auto-updated by `scripts/alpaca_paper_trade.py` -- last run 2026-12-07._

**Status page; results are early and statistically weak.** Per [PAPER_TRADING_PROTOCOL.md](PAPER_TRADING_PROTOCOL.md), a minimum 3-month evaluation window was pre-committed before any Sharpe/P&L number here would be statistically meaningful -- showing one earlier would just be noise dressed up as a result. This page shows the system is genuinely running against a live Alpaca paper account, nothing more, until that window closes.

- **Days into evaluation window**: 107 / 90 (0 remaining before a go/no-go is even eligible)
- **Account equity**: $98,245.99

## Open positions

| symbol | side | qty | market value |
|---|---|---|---|
| CSX | short | -109 | $-5,692.52 |
| JBLU | short | -1357 | $-5,088.75 |
| KO | long | 60.608488612 | $5,849.77 |
| LUV | long | 114.07395429 | $5,316.99 |
| PEP | short | -41 | $-5,705.35 |
| UNP | long | 18.707579316 | $5,643.33 |

## Per-pair status

| pair | position | z_entry | z_exit |
|---|---|---|---|
| V / MA | flat | 1.0 | 0.5 |
| KO / PEP | short spread | 1.0 | 0.25 |
| UNP / CSX | short spread | 1.5 | 0.5 |
| LUV / JBLU | short spread | 1.5 | 0.5 |

## Performance (from actual broker fills)

73 trading days from 2026-08-24; Sharpe is annualized (x sqrt 252) on a short sample, so treat it as descriptive, not significant.

| | total $ | ann. Sharpe | daily vol |
|---|---|---|---|
| V / MA | $-63 | -0.70 | 0.02% |
| KO / PEP | $357 | 1.59 | 0.05% |
| UNP / CSX | $160 | 1.71 | 0.02% |
| LUV / JBLU | $-2,363 | -3.66 | 0.14% |
| Combined (all 4) | $-1,909 | -2.81 | 0.15% |
| Combined (ex LUV/JBLU) | $454 | 1.88 | 0.05% |

### vs S&P 500 (SPY), same window

| | return | ann. Sharpe | corr w/ SPY | beta |
|---|---|---|---|---|
| SPY | -4.4% | -0.73 | | |
| Combined (all 4) | -1.91% | -2.81 | 0.07 | 0.01 |
| Combined (ex LUV/JBLU) | +0.45% | 1.88 | 0.10 | 0.00 |
