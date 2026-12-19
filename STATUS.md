# Agent status

_Updated 2026-12-19 19:45 UTC · paper trading_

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
| BTC-USD | 47,012.67 | range | 46444.44 | 48735.36 | - | waiting for a bullish 1h candle at support |
| ETH-USD | 1,547.83 | range | 1515.25 | 1689.58 | bullish pin bar | target 1689.5800 pays 6.76% vs risk 7.00% after 2.4% fees; need 2:1 |
| SOL-USD | 59.89 | up | 58.47 | 63.1 | - | waiting for a bullish 1h candle at support |
| PAXG-USD | 3,633.12 | range | 3632.0 | 3671.725 | - | waiting for a bullish 1h candle at support |

### priceaction: last closed trades

| product | result | P&L | why it was taken |
|---|---|---|---|
| SOL-USD | stop | $-5.07 | breakout-retest at 73.2400 (1 touches), 6h trend range, 1h bullish pin bar |

### trend: last closed trades

| product | result | P&L | why it was taken |
|---|---|---|---|
| BTC-USD | timeout | $-4.64 | above rising 50d SMA (81541.56), pullback entry |
| BTC-USD | timeout | $-2.73 | above rising 50d SMA (81023.76), pullback entry |
