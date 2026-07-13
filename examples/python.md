# Gate.io Market Data Scraper — Python (apify-client) examples

Call the hosted Actor **[logiover/gateio-market-scraper](https://apify.com/logiover/gateio-market-scraper)** from Python with the official [`apify-client`](https://pypi.org/project/apify-client/). Documentation only — the Actor runs on Apify.

## Install

```bash
pip install apify-client
```

## Pull the USDT market and read tickers

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/gateio-market-scraper").call(run_input={
    "quoteCurrencies": ["USDT"],
    "sortBy": "quote_volume",
})

for t in list(client.dataset(run["defaultDatasetId"]).iterate_items())[:20]:
    print(f"{t['currencyPair']:<14} {t['lastPrice']:<14} {t['changePercent24h']}%  vol {t['quoteVolume']}")
```

## Top gainers and losers (pandas)

```python
import pandas as pd

run = client.actor("logiover/gateio-market-scraper").call(run_input={
    "quoteCurrencies": ["USDT"],
    "sortBy": "change_percentage",
    "maxPairs": 0,
})

df = pd.DataFrame(client.dataset(run["defaultDatasetId"]).iterate_items())
df = df.sort_values("changePercent24h", ascending=False)
print("Top gainers:\n", df[["currencyPair", "changePercent24h", "quoteVolume"]].head(5))
print("Top losers:\n", df[["currencyPair", "changePercent24h", "quoteVolume"]].tail(5))
```

## Build a price time series for one pair

```python
import json, time

with open("btc_usdt_series.jsonl", "a") as f:
    for _ in range(10):  # 10 snapshots, one per minute
        run = client.actor("logiover/gateio-market-scraper").call(run_input={
            "quoteCurrencies": ["USDT"],
            "maxPairs": 0,
        })
        for t in client.dataset(run["defaultDatasetId"]).iterate_items():
            if t["currencyPair"] == "BTC_USDT":
                f.write(json.dumps({"t": t["scrapedAt"], "price": t["lastPrice"]}) + "\n")
                break
        time.sleep(60)
```

## Export to Excel

```python
with open("gateio-market.xlsx", "wb") as f:
    f.write(client.dataset(run["defaultDatasetId"]).download_items(item_format="xlsx"))
```

Docs: [apify-client Python](https://docs.apify.com/api/client/python/)

More: [README](../README.md) · [CLI](./cli.md) · [API / cURL](./api-curl.md) · [JavaScript](./javascript.md)
