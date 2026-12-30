# Agent status

_Updated 2026-12-30 20:44 UTC · paper trading_

| agent | equity | return | open | closed | wins | realized P&L | AI spend (month) |
|---|---|---|---|---|---|---|---|
| follow | $957.32 | -4.27% | 0 | 14 | 3 | $-42.68 | $0.00 |
| priceaction | $994.93 | -0.51% | 0 | 1 | 0 | $-5.07 | $0.00 |
| trend | $992.63 | -0.74% | 0 | 2 | 0 | $-7.37 | $0.00 |

### follow: last closed trades

| product | result | P&L | why it was taken |
|---|---|---|---|
| BTC-USD | timeout | $+1.59 | 1/1 followed traders long, avg weight 34% |
| ETH-USD | target | $+5.85 | 1/1 followed traders long, avg weight 59% |
| ETH-USD | stop | $-5.54 | 1/1 followed traders long, avg weight 32% |
| BTC-USD | stop | $-10.71 | 1/1 followed traders long, avg weight 17% |
| ETH-USD | stop | $-5.33 | 1/1 followed traders long, avg weight 15% |

### priceaction: chart read (6h structure, 1h trigger)

| product | price | 6h trend | support | resistance | 1h candle | setup / why not |
|---|---|---|---|---|---|---|
| BTC-USD | 48,277.66 | down | 48619.65 | 48735.36 | - | downtrend: no longs |
| ETH-USD | 1,560.81 | range | 1535.65 | 1585.35 | bullish pin bar | target 1582.1000 pays -1.04% vs risk 5.51% after 2.4% fees; need 2:1 |
| SOL-USD | 58.88 | range | 58.47 | 60.535 | bullish pin bar | target 60.4000 pays 0.18% vs risk 3.98% after 2.4% fees; need 2:1 |
| PAXG-USD | 3,514.13 | down | 3487.83 | 3561.87 | - | downtrend: no longs |

### priceaction: last closed trades

| product | result | P&L | why it was taken |
|---|---|---|---|
| SOL-USD | stop | $-5.07 | breakout-retest at 73.2400 (1 touches), 6h trend range, 1h bullish pin bar |

### trend: last closed trades

| product | result | P&L | why it was taken |
|---|---|---|---|
| BTC-USD | timeout | $-4.64 | above rising 50d SMA (81541.56), pullback entry |
| BTC-USD | timeout | $-2.73 | above rising 50d SMA (81023.76), pullback entry |
