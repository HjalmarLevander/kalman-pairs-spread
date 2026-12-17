# Live Paper-Trading Status

_Auto-updated by `scripts/alpaca_paper_trade.py` -- last run 2026-12-17._

**Status page; results are early and statistically weak.** Per [PAPER_TRADING_PROTOCOL.md](PAPER_TRADING_PROTOCOL.md), a minimum 3-month evaluation window was pre-committed before any Sharpe/P&L number here would be statistically meaningful -- showing one earlier would just be noise dressed up as a result. This page shows the system is genuinely running against a live Alpaca paper account, nothing more, until that window closes.

- **Days into evaluation window**: 117 / 90 (0 remaining before a go/no-go is even eligible)
- **Account equity**: $98,133.11

## Open positions

| symbol | side | qty | market value |
|---|---|---|---|
| CSX | long | 159.331406153 | $7,490.17 |
| KO | long | 56.154079861 | $5,202.39 |
| LUV | long | 114.07395429 | $4,690.15 |
| MA | long | 13.062864019 | $8,414.44 |
| PEP | short | -38 | $-5,183.77 |
| UNP | short | -27 | $-7,493.58 |
| V | short | -20 | $-8,432.40 |

## Per-pair status

| pair | position | z_entry | z_exit |
|---|---|---|---|
| V / MA | long spread | 1.0 | 0.5 |
| KO / PEP | short spread | 1.0 | 0.25 |
| UNP / CSX | long spread | 1.5 | 0.5 |
| LUV / JBLU | flat | 1.5 | 0.5 |

## Performance (from actual broker fills)

81 trading days from 2026-08-24; Sharpe is annualized (x sqrt 252) on a short sample, so treat it as descriptive, not significant.

| | total $ | ann. Sharpe | daily vol |
|---|---|---|---|
| V / MA | $-107 | -1.09 | 0.02% |
| KO / PEP | $440 | 1.85 | 0.05% |
| UNP / CSX | $183 | 1.60 | 0.02% |
| LUV / JBLU | $-2,274 | -2.99 | 0.15% |
| Combined (all 4) | $-1,758 | -2.17 | 0.16% |
| Combined (ex LUV/JBLU) | $516 | 1.92 | 0.05% |

### vs S&P 500 (SPY), same window

| | return | ann. Sharpe | corr w/ SPY | beta |
|---|---|---|---|---|
| SPY | -8.6% | -1.38 | | |
| Combined (all 4) | -1.76% | -2.17 | 0.11 | 0.01 |
| Combined (ex LUV/JBLU) | +0.52% | 1.92 | 0.12 | 0.01 |

### Per trade

Round trips from broker fills (open trades marked at last close, not counted in the stats).

| pair | closed trades | wins | median $/trade | mean $/trade | open now |
|---|---|---|---|---|---|
| V / MA | 5 | 3 | $1 | $-13 | $-44 (since 2026-12-10) |
| KO / PEP | 5 | 4 | $104 | $87 | $4 (since 2026-12-16) |
| UNP / CSX | 5 | 5 | $55 | $38 | $-7 (since 2026-12-14) |
| LUV / JBLU | 1 | 0 | $-2,324 | $-2,324 | $50 (since 2026-11-27) |
