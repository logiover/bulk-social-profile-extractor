# Python — Bulk Social Profile Extractor

Call the [Bulk Social Profile Extractor](https://apify.com/logiover/bulk-social-profile-extractor) from Python with the official `apify-client`. These snippets **invoke the hosted Actor** — no Actor source code is included in this repo.

## Install

```bash
pip install apify-client
```

## Run the Actor and read the dataset

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/bulk-social-profile-extractor").call(run_input={
    "urls": ["stripe.com", "github.com", "figma.com", "notion.so"],
    "maxConcurrency": 20,
})

for row in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(row["domain"], row["platform"], row["profileUrl"])
```

## Group all profiles by domain

```python
from collections import defaultdict

by_domain = defaultdict(list)
for row in client.dataset(run["defaultDatasetId"]).iterate_items():
    if row.get("profileUrl"):
        by_domain[row["domain"]].append({
            "platform": row["platform"],
            "url": row["profileUrl"],
            "handle": row.get("handle"),
        })

for domain, profiles in by_domain.items():
    print(domain, "->", len(profiles), "profiles")
```

## Build a LinkedIn-only lead list

```python
linkedin = [
    {"company": r["domain"], "linkedin": r["profileUrl"], "handle": r.get("handle")}
    for r in client.dataset(run["defaultDatasetId"]).iterate_items()
    if r.get("platform") == "LinkedIn" and r.get("profileUrl")
]
print(linkedin)
```

## Export to a pandas DataFrame / CSV

```python
import pandas as pd
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("logiover/bulk-social-profile-extractor").call(run_input={
    "urls": ["stripe.com", "github.com", "notion.so"],
})

items = list(client.dataset(run["defaultDatasetId"]).iterate_items())
df = pd.DataFrame(items)
df.to_csv("social-profiles.csv", index=False)
print(df[["domain", "platform", "profileUrl", "handle"]].head(20))
```

## Scan domains loaded from a file

```python
from apify_client import ApifyClient

with open("domains.txt") as fh:
    urls = [line.strip() for line in fh if line.strip()]

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("logiover/bulk-social-profile-extractor").call(run_input={
    "urls": urls,
    "maxConcurrency": 50,
})
print("Dataset:", run["defaultDatasetId"])
```

▶️ **Actor page:** https://apify.com/logiover/bulk-social-profile-extractor
