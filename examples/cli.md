# Apify CLI — Bulk Social Profile Extractor

Run the [Bulk Social Profile Extractor](https://apify.com/logiover/bulk-social-profile-extractor) from your terminal with the Apify CLI. These snippets **call the hosted Actor** — there is no Actor source code in this repo.

## Install & log in

```bash
npm install -g apify-cli
apify login   # paste your API token from https://console.apify.com/account/integrations
```

## Run with the built-in sample (empty input)

```bash
apify call logiover/bulk-social-profile-extractor
```

## Scan your own list of domains

```bash
apify call logiover/bulk-social-profile-extractor \
  --input='{
    "urls": ["stripe.com", "github.com", "figma.com", "notion.so"],
    "maxConcurrency": 20
  }'
```

## Large lead-gen list, higher concurrency

```bash
apify call logiover/bulk-social-profile-extractor \
  --input='{
    "urls": ["shopify.com", "vercel.com", "linear.app", "airtable.com", "cloudflare.com", "mongodb.com"],
    "maxConcurrency": 50
  }'
```

## Build the domain list from a file

```bash
jq -Rn '{ urls: [inputs], maxConcurrency: 50 }' domains.txt \
  | apify call logiover/bulk-social-profile-extractor --input-file=-
```

## Download the results

```bash
apify datasets:get-items <DATASET_ID> --format=csv  > social-profiles.csv
apify datasets:get-items <DATASET_ID> --format=json > social-profiles.json
```

## Tips

- Provide bare domains (`stripe.com`) and scan **homepages** — social links almost always live in the footer or header.
- Filter the output by `platform` (e.g. `LinkedIn`) to build a per-network lead list.
- If a domain returns `totalProfilesFound: 0`, its homepage may be a JavaScript SPA that doesn't render links in static HTML — use the Website Contact Scraper for those.

▶️ **Actor page:** https://apify.com/logiover/bulk-social-profile-extractor
