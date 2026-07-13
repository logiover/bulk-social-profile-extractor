# API / curl — Bulk Social Profile Extractor

Call the [Bulk Social Profile Extractor](https://apify.com/logiover/bulk-social-profile-extractor) over the Apify REST API. Replace `YOUR_APIFY_TOKEN` with the token from **Apify Console → Settings → Integrations**. These requests **invoke the hosted Actor** — no Actor source code lives in this repo.

## Run and get results in one call (synchronous)

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~bulk-social-profile-extractor/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "urls": ["stripe.com", "github.com", "figma.com", "notion.so"],
        "maxConcurrency": 20
      }'
```

### Get CSV instead of JSON

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~bulk-social-profile-extractor/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN&format=csv" \
  -H "Content-Type: application/json" \
  -d '{ "urls": ["stripe.com", "notion.so"] }' \
  -o social-profiles.csv
```

## Start async, then fetch the dataset

```bash
# 1. Start the run
curl -X POST "https://api.apify.com/v2/acts/logiover~bulk-social-profile-extractor/runs?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "urls": ["stripe.com", "github.com"], "maxConcurrency": 50 }'
# → note "id" and "defaultDatasetId"

# 2. Poll status
curl "https://api.apify.com/v2/actor-runs/RUN_ID?token=YOUR_APIFY_TOKEN"

# 3. Fetch items
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_APIFY_TOKEN&format=json"
```

## Build a per-platform list after the run (e.g. LinkedIn only)

```bash
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_APIFY_TOKEN&format=csv&fields=domain,platform,profileUrl,handle&filter=platform%3DLinkedIn"
```

## Notes

- Use `logiover~bulk-social-profile-extractor` (tilde) in the API path; `logiover/bulk-social-profile-extractor` (slash) in the CLI/SDKs.
- `format` accepts `json`, `csv`, `xlsx`, `xml`, `jsonl`.
- For large lists, prefer the async pattern so the connection doesn't stay open for the whole run.

▶️ **Actor page:** https://apify.com/logiover/bulk-social-profile-extractor
