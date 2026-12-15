# Live Paper-Trading Status

_Auto-updated by `scripts/alpaca_paper_trade.py` -- last run 2026-12-14._

**Status page; results are early and statistically weak.** Per [PAPER_TRADING_PROTOCOL.md](PAPER_TRADING_PROTOCOL.md), a minimum 3-month evaluation window was pre-committed before any Sharpe/P&L number here would be statistically meaningful -- showing one earlier would just be noise dressed up as a result. This page shows the system is genuinely running against a live Alpaca paper account, nothing more, until that window closes.

- **Days into evaluation window**: 114 / 90 (0 remaining before a go/no-go is even eligible)
- **Account equity**: $98,296.90

## Open positions

| symbol | side | qty | market value |
|---|---|---|---|
| CSX | long | 159.331406153 | $7,663.84 |
| LUV | long | 114.07395429 | $4,824.19 |
| MA | long | 13.062864019 | $8,600.62 |
| UNP | short | -27 | $-7,673.40 |
| V | short | -20 | $-8,619.00 |

## Per-pair status

| pair | position | z_entry | z_exit |
|---|---|---|---|
| V / MA | long spread | 1.0 | 0.5 |
| KO / PEP | flat | 1.0 | 0.25 |
| UNP / CSX | long spread | 1.5 | 0.5 |
| LUV / JBLU | flat | 1.5 | 0.5 |

## Performance (from actual broker fills)

78 trading days from 2026-08-24; Sharpe is annualized (x sqrt 252) on a short sample, so treat it as descriptive, not significant.

| | total $ | ann. Sharpe | daily vol |
|---|---|---|---|
| V / MA | $-71 | -0.77 | 0.02% |
| KO / PEP | $436 | 1.87 | 0.05% |
| UNP / CSX | $190 | 1.96 | 0.02% |
| LUV / JBLU | $-1,988 | -2.69 | 0.15% |
| Combined (all 4) | $-1,433 | -1.84 | 0.16% |
| Combined (ex LUV/JBLU) | $555 | 2.20 | 0.05% |

### vs S&P 500 (SPY), same window

| | return | ann. Sharpe | corr w/ SPY | beta |
|---|---|---|---|---|
| SPY | -7.4% | -1.21 | | |
| Combined (all 4) | -1.43% | -1.84 | 0.10 | 0.01 |
| Combined (ex LUV/JBLU) | +0.55% | 2.20 | 0.08 | 0.00 |

### Per trade

Round trips from broker fills (open trades marked at last close, not counted in the stats).

| pair | closed trades | wins | median $/trade | mean $/trade | open now |
|---|---|---|---|---|---|
| V / MA | 5 | 3 | $1 | $-13 | $-9 (since 2026-12-10) |
| KO / PEP | 5 | 4 | $104 | $87 | - |
| UNP / CSX | 5 | 5 | $55 | $38 | $-53 (since 2026-12-14) |
| LUV / JBLU | 1 | 0 | $-2,324 | $-2,324 | $337 (since 2026-11-27) |
