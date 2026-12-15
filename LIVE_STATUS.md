# Live Paper-Trading Status

_Auto-updated by `scripts/alpaca_paper_trade.py` -- last run 2026-12-15._

**Status page; results are early and statistically weak.** Per [PAPER_TRADING_PROTOCOL.md](PAPER_TRADING_PROTOCOL.md), a minimum 3-month evaluation window was pre-committed before any Sharpe/P&L number here would be statistically meaningful -- showing one earlier would just be noise dressed up as a result. This page shows the system is genuinely running against a live Alpaca paper account, nothing more, until that window closes.

- **Days into evaluation window**: 115 / 90 (0 remaining before a go/no-go is even eligible)
- **Account equity**: $98,282.91

## Open positions

| symbol | side | qty | market value |
|---|---|---|---|
| CSX | long | 159.331406153 | $7,518.05 |
| LUV | long | 114.07395429 | $4,826.47 |
| MA | long | 13.062864019 | $8,393.41 |
| UNP | short | -27 | $-7,574.31 |
| V | short | -20 | $-8,380.40 |

## Per-pair status

| pair | position | z_entry | z_exit |
|---|---|---|---|
| V / MA | long spread | 1.0 | 0.5 |
| KO / PEP | flat | 1.0 | 0.25 |
| UNP / CSX | long spread | 1.5 | 0.5 |
| LUV / JBLU | flat | 1.5 | 0.5 |

## Performance (from actual broker fills)

79 trading days from 2026-08-24; Sharpe is annualized (x sqrt 252) on a short sample, so treat it as descriptive, not significant.

| | total $ | ann. Sharpe | daily vol |
|---|---|---|---|
| V / MA | $-118 | -1.23 | 0.02% |
| KO / PEP | $436 | 1.85 | 0.05% |
| UNP / CSX | $122 | 1.16 | 0.02% |
| LUV / JBLU | $-2,167 | -2.90 | 0.15% |
| Combined (all 4) | $-1,727 | -2.16 | 0.16% |
| Combined (ex LUV/JBLU) | $440 | 1.67 | 0.05% |

### vs S&P 500 (SPY), same window

| | return | ann. Sharpe | corr w/ SPY | beta |
|---|---|---|---|---|
| SPY | -8.4% | -1.38 | | |
| Combined (all 4) | -1.73% | -2.16 | 0.11 | 0.02 |
| Combined (ex LUV/JBLU) | +0.44% | 1.67 | 0.11 | 0.00 |

### Per trade

Round trips from broker fills (open trades marked at last close, not counted in the stats).

| pair | closed trades | wins | median $/trade | mean $/trade | open now |
|---|---|---|---|---|---|
| V / MA | 5 | 3 | $1 | $-13 | $-56 (since 2026-12-10) |
| KO / PEP | 5 | 4 | $104 | $87 | - |
| UNP / CSX | 5 | 5 | $55 | $38 | $-68 (since 2026-12-14) |
| LUV / JBLU | 1 | 0 | $-2,324 | $-2,324 | $158 (since 2026-11-27) |
