# JavaScript / Node.js — Bulk Social Profile Extractor

Call the [Bulk Social Profile Extractor](https://apify.com/logiover/bulk-social-profile-extractor) from JavaScript with the official `apify-client`. These snippets **invoke the hosted Actor** — no Actor source code is included in this repo.

## Install

```bash
npm install apify-client
```

## Run the Actor and read the dataset

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/bulk-social-profile-extractor').call({
    urls: ['stripe.com', 'github.com', 'figma.com', 'notion.so'],
    maxConcurrency: 20,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();

for (const row of items) {
    console.log(`${row.domain}\t${row.platform}\t${row.profileUrl}`);
}
```

## Group all profiles by domain

```javascript
const byDomain = {};
for (const row of items) {
    (byDomain[row.domain] ??= []).push({ platform: row.platform, url: row.profileUrl, handle: row.handle });
}
console.log(JSON.stringify(byDomain, null, 2));
```

## Build a LinkedIn-only lead list

```javascript
const linkedin = items
    .filter((r) => r.platform === 'LinkedIn' && r.profileUrl)
    .map((r) => ({ company: r.domain, linkedin: r.profileUrl, handle: r.handle }));
console.log(linkedin);
```

## Scan a list loaded from a file

```javascript
import { readFileSync } from 'node:fs';
import { ApifyClient } from 'apify-client';

const urls = readFileSync('domains.txt', 'utf8')
    .split('\n')
    .map((l) => l.trim())
    .filter(Boolean);

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });
const run = await client.actor('logiover/bulk-social-profile-extractor').call({ urls, maxConcurrency: 50 });
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(`Found ${items.length} profile rows across ${new Set(items.map((i) => i.domain)).size} domains`);
```

## CommonJS variant

```javascript
const { ApifyClient } = require('apify-client');
const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });
// ...same as above
```

▶️ **Actor page:** https://apify.com/logiover/bulk-social-profile-extractor
