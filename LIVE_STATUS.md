# Live Paper-Trading Status

_Auto-updated by `scripts/alpaca_paper_trade.py` -- last run 2026-12-08._

**Status page; results are early and statistically weak.** Per [PAPER_TRADING_PROTOCOL.md](PAPER_TRADING_PROTOCOL.md), a minimum 3-month evaluation window was pre-committed before any Sharpe/P&L number here would be statistically meaningful -- showing one earlier would just be noise dressed up as a result. This page shows the system is genuinely running against a live Alpaca paper account, nothing more, until that window closes.

- **Days into evaluation window**: 108 / 90 (0 remaining before a go/no-go is even eligible)
- **Account equity**: $98,550.00

## Open positions

| symbol | side | qty | market value |
|---|---|---|---|
| CSX | short | -109 | $-5,560.64 |
| JBLU | short | -1357 | $-4,776.64 |
| LUV | long | 114.07395429 | $5,212.04 |
| UNP | long | 18.707579316 | $5,537.63 |

## Per-pair status

| pair | position | z_entry | z_exit |
|---|---|---|---|
| V / MA | flat | 1.0 | 0.5 |
| KO / PEP | flat | 1.0 | 0.25 |
| UNP / CSX | short spread | 1.5 | 0.5 |
| LUV / JBLU | short spread | 1.5 | 0.5 |

## Performance (from actual broker fills)

74 trading days from 2026-08-24; Sharpe is annualized (x sqrt 252) on a short sample, so treat it as descriptive, not significant.

| | total $ | ann. Sharpe | daily vol |
|---|---|---|---|
| V / MA | $-63 | -0.70 | 0.02% |
| KO / PEP | $416 | 1.83 | 0.05% |
| UNP / CSX | $178 | 1.89 | 0.02% |
| LUV / JBLU | $-2,117 | -3.17 | 0.14% |
| Combined (all 4) | $-1,586 | -2.23 | 0.15% |
| Combined (ex LUV/JBLU) | $532 | 2.16 | 0.05% |

### vs S&P 500 (SPY), same window

| | return | ann. Sharpe | corr w/ SPY | beta |
|---|---|---|---|---|
| SPY | -5.3% | -0.90 | | |
| Combined (all 4) | -1.59% | -2.23 | 0.05 | 0.01 |
| Combined (ex LUV/JBLU) | +0.53% | 2.16 | 0.08 | 0.00 |
