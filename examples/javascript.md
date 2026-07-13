# Gate.io Market Data Scraper — JavaScript (apify-client) examples

Call the hosted Actor **[logiover/gateio-market-scraper](https://apify.com/logiover/gateio-market-scraper)** from Node.js with the official [`apify-client`](https://www.npmjs.com/package/apify-client). Documentation only — the Actor runs on Apify.

## Install

```bash
npm install apify-client
```

## Pull the USDT market and read tickers

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/gateio-market-scraper').call({
  quoteCurrencies: ['USDT'],
  sortBy: 'quote_volume',
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const t of items.slice(0, 20)) {
  console.log(t.currencyPair, t.lastPrice, `${t.changePercent24h}%`, `vol ${t.quoteVolume}`);
}
```

## Top gainers and losers

```javascript
const run = await client.actor('logiover/gateio-market-scraper').call({
  quoteCurrencies: ['USDT'],
  sortBy: 'change_percentage',
  maxPairs: 0,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();

const sorted = [...items].sort((a, b) => b.changePercent24h - a.changePercent24h);
console.log('Top gainers:', sorted.slice(0, 5).map((t) => `${t.currencyPair} ${t.changePercent24h}%`));
console.log('Top losers:', sorted.slice(-5).map((t) => `${t.currencyPair} ${t.changePercent24h}%`));
```

## Spread check for arbitrage (bid/ask)

```javascript
const run = await client.actor('logiover/gateio-market-scraper').call({
  quoteCurrencies: ['USDT'],
  maxPairs: 0,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();

const spreads = items
  .filter((t) => t.lowestAsk && t.highestBid)
  .map((t) => ({
    pair: t.currencyPair,
    spreadPct: ((t.lowestAsk - t.highestBid) / t.lowestAsk) * 100,
    quoteVolume: t.quoteVolume,
  }))
  .filter((r) => r.quoteVolume > 1_000_000)
  .sort((a, b) => b.spreadPct - a.spreadPct);

console.table(spreads.slice(0, 15));
```

## Export to Excel

```javascript
import { writeFileSync } from 'node:fs';

const buffer = await client.dataset(run.defaultDatasetId).downloadItems('xlsx');
writeFileSync('gateio-market.xlsx', buffer);
```

Docs: [apify-client JS](https://docs.apify.com/api/client/js/)

More: [README](../README.md) · [CLI](./cli.md) · [API / cURL](./api-curl.md) · [Python](./python.md)
