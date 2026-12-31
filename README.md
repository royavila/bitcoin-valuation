# Bitcoin Valuation

A for-fun page that compares Bitcoin's price with the value settled on its blockchain.

Live page: https://royavila.github.io/bitcoin-valuation/

## Formula

    price = value settled / (turnover x coins)

- **Value settled:** estimated US dollar value sent on-chain over the last 365 days
- **Turnover:** value settled / average market value
- **Coins:** bitcoins in existence

Using a turnover taken from today's price only returns today's price. The slider lets you try other values as what-if scenarios.

## Data

- Settled value: [Blockchain.com](https://www.blockchain.com/explorer/charts), saved daily to `data.json` by GitHub Actions
- Older prices: [Coin Metrics](https://coinmetrics.io/) (now part of Talos), used under the [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) licence
- Recent and live prices: [CoinGecko](https://www.coingecko.com/)

Coin supply is estimated from Coin Metrics data and the block reward. Other data providers give different settled values.

## Disclaimer

This is a hobby project with no charges or profit. It is not investment advice.
