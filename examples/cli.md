# Gate.io Market Data Scraper — Apify CLI examples

Run the hosted Actor **[logiover/gateio-market-scraper](https://apify.com/logiover/gateio-market-scraper)** from your terminal with the Apify CLI. Documentation only — the Actor runs on Apify.

## Install & log in

```bash
npm install -g apify-cli
apify login
```

## Full USDT market, most liquid first

```bash
apify call logiover/gateio-market-scraper --input '{
  "quoteCurrencies": ["USDT"],
  "sortBy": "quote_volume"
}'
```

## Top 20 movers across all pairs

```bash
apify call logiover/gateio-market-scraper --input '{
  "sortBy": "change_percentage",
  "maxPairs": 20
}'
```

## BTC- and ETH-quoted pairs only

```bash
apify call logiover/gateio-market-scraper --input '{
  "quoteCurrencies": ["BTC", "ETH"],
  "sortBy": "quote_volume"
}'
```

## Entire spot market (all 2,200+ pairs)

```bash
apify call logiover/gateio-market-scraper --input '{
  "maxPairs": 0
}'
```

## Save the output to a local file

```bash
apify call logiover/gateio-market-scraper \
  --input '{ "quoteCurrencies": ["USDT"], "sortBy": "quote_volume", "maxPairs": 0 }' \
  --output-dataset > gateio-usdt.json
```

Docs: [Apify CLI reference](https://docs.apify.com/cli)

More: [README](../README.md) · [API / cURL](./api-curl.md) · [JavaScript](./javascript.md) · [Python](./python.md)
