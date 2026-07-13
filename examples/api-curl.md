# Gate.io Market Data Scraper — API / cURL examples

Call the hosted Actor **[logiover/gateio-market-scraper](https://apify.com/logiover/gateio-market-scraper)** over the Apify REST API. Documentation only — the Actor runs on Apify. Replace `YOUR_APIFY_TOKEN` with your token from [console.apify.com/account/integrations](https://console.apify.com/account/integrations).

## Run synchronously and get dataset items in one call

```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~gateio-market-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "quoteCurrencies": ["USDT"],
    "sortBy": "quote_volume"
  }'
```

## Top 20 movers across all pairs

```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~gateio-market-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "sortBy": "change_percentage",
    "maxPairs": 20
  }'
```

## Get CSV directly (full USDT market)

```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~gateio-market-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN&format=csv" \
  -H "Content-Type: application/json" \
  -d '{ "quoteCurrencies": ["USDT"], "maxPairs": 0 }' \
  -o gateio-usdt.csv
```

## Poll a specific pair for a price time series

```bash
# Run every minute (e.g. via cron) and append the BTC_USDT row to a log
curl -s -X POST \
  "https://api.apify.com/v2/acts/logiover~gateio-market-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "quoteCurrencies": ["USDT"], "maxPairs": 0 }' \
  | jq -c '.[] | select(.currencyPair == "BTC_USDT")' >> btc_usdt_series.jsonl
```

Docs: [Apify API reference](https://docs.apify.com/api/v2) · [run-sync-get-dataset-items](https://docs.apify.com/api/v2/act-run-sync-get-dataset-items-post)

More: [README](../README.md) · [CLI](./cli.md) · [JavaScript](./javascript.md) · [Python](./python.md)
