# Live Paper-Trading Status

_Auto-updated by `scripts/alpaca_paper_trade.py` -- last run 2026-12-09._

**Status page; results are early and statistically weak.** Per [PAPER_TRADING_PROTOCOL.md](PAPER_TRADING_PROTOCOL.md), a minimum 3-month evaluation window was pre-committed before any Sharpe/P&L number here would be statistically meaningful -- showing one earlier would just be noise dressed up as a result. This page shows the system is genuinely running against a live Alpaca paper account, nothing more, until that window closes.

- **Days into evaluation window**: 109 / 90 (0 remaining before a go/no-go is even eligible)
- **Account equity**: $98,613.83

## Open positions

| symbol | side | qty | market value |
|---|---|---|---|
| JBLU | short | -1357 | $-4,525.60 |
| LUV | long | 114.07395429 | $5,024.96 |

## Per-pair status

| pair | position | z_entry | z_exit |
|---|---|---|---|
| V / MA | flat | 1.0 | 0.5 |
| KO / PEP | flat | 1.0 | 0.25 |
| UNP / CSX | flat | 1.5 | 0.5 |
| LUV / JBLU | flat | 1.5 | 0.5 |

## Performance (from actual broker fills)

75 trading days from 2026-08-24; Sharpe is annualized (x sqrt 252) on a short sample, so treat it as descriptive, not significant.

| | total $ | ann. Sharpe | daily vol |
|---|---|---|---|
| V / MA | $-63 | -0.69 | 0.02% |
| KO / PEP | $436 | 1.90 | 0.05% |
| UNP / CSX | $178 | 1.87 | 0.02% |
| LUV / JBLU | $-1,905 | -2.78 | 0.14% |
| Combined (all 4) | $-1,354 | -1.86 | 0.15% |
| Combined (ex LUV/JBLU) | $551 | 2.23 | 0.05% |

### vs S&P 500 (SPY), same window

| | return | ann. Sharpe | corr w/ SPY | beta |
|---|---|---|---|---|
| SPY | -4.9% | -0.81 | | |
| Combined (all 4) | -1.35% | -1.86 | 0.06 | 0.01 |
| Combined (ex LUV/JBLU) | +0.55% | 2.23 | 0.08 | 0.00 |
