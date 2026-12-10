# Live Paper-Trading Status

_Auto-updated by `scripts/alpaca_paper_trade.py` -- last run 2026-12-10._

**Status page; results are early and statistically weak.** Per [PAPER_TRADING_PROTOCOL.md](PAPER_TRADING_PROTOCOL.md), a minimum 3-month evaluation window was pre-committed before any Sharpe/P&L number here would be statistically meaningful -- showing one earlier would just be noise dressed up as a result. This page shows the system is genuinely running against a live Alpaca paper account, nothing more, until that window closes.

- **Days into evaluation window**: 110 / 90 (0 remaining before a go/no-go is even eligible)
- **Account equity**: $98,407.73

## Open positions

| symbol | side | qty | market value |
|---|---|---|---|
| LUV | long | 114.07395429 | $4,839.02 |
| MA | long | 13.062864019 | $8,781.38 |
| V | short | -20 | $-8,735.20 |

## Per-pair status

| pair | position | z_entry | z_exit |
|---|---|---|---|
| V / MA | long spread | 1.0 | 0.5 |
| KO / PEP | flat | 1.0 | 0.25 |
| UNP / CSX | flat | 1.5 | 0.5 |
| LUV / JBLU | flat | 1.5 | 0.5 |

## Performance (from actual broker fills)

76 trading days from 2026-08-24; Sharpe is annualized (x sqrt 252) on a short sample, so treat it as descriptive, not significant.

| | total $ | ann. Sharpe | daily vol |
|---|---|---|---|
| V / MA | $-63 | -0.69 | 0.02% |
| KO / PEP | $436 | 1.89 | 0.05% |
| UNP / CSX | $190 | 1.98 | 0.02% |
| LUV / JBLU | $-2,090 | -3.01 | 0.15% |
| Combined (all 4) | $-1,527 | -2.07 | 0.15% |
| Combined (ex LUV/JBLU) | $563 | 2.26 | 0.05% |

### vs S&P 500 (SPY), same window

| | return | ann. Sharpe | corr w/ SPY | beta |
|---|---|---|---|---|
| SPY | -4.8% | -0.79 | | |
| Combined (all 4) | -1.53% | -2.07 | 0.05 | 0.01 |
| Combined (ex LUV/JBLU) | +0.56% | 2.26 | 0.08 | 0.00 |
