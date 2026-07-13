# Bulk Social Profile Extractor 👥 — Twitter, LinkedIn, Instagram & More (No API Key)

[![Apify Actor](https://img.shields.io/badge/Apify-Run%20Actor-00A67E?logo=apify&logoColor=white)](https://apify.com/logiover/bulk-social-profile-extractor)
[![No API key](https://img.shields.io/badge/No%20API%20key-required-2ea44f)](https://apify.com/logiover/bulk-social-profile-extractor)
[![Pay per result](https://img.shields.io/badge/Pricing-Pay%20per%20result-1C7ED6)](https://apify.com/logiover/bulk-social-profile-extractor)
[![Export](https://img.shields.io/badge/Export-JSON%20%7C%20CSV%20%7C%20Excel-F59E0B)](https://apify.com/logiover/bulk-social-profile-extractor)

### ▶️ [Run the Bulk Social Profile Extractor on Apify →](https://apify.com/logiover/bulk-social-profile-extractor)

> 📄 **This repository is documentation only.** The Actor itself runs on the Apify platform — there is no source code here. Use this page to learn what the tool does, see the input/output shape, and copy ready-to-run API, CLI, JavaScript and Python snippets that call the hosted Actor.

---

## What is the Bulk Social Profile Extractor?

The **Bulk Social Profile Extractor** is an Apify Actor that finds **social media profiles from thousands of company domains in a single run**. Give it a list of domains or URLs and it fetches each homepage and automatically discovers links to **Twitter/X, LinkedIn (company, personal, school), Facebook, Instagram, YouTube, TikTok, GitHub, Discord, Reddit, Medium, Twitch, Pinterest, WhatsApp, Telegram, Bluesky, Threads, Mastodon and Snapchat** — 19 platforms in all.

Each profile found becomes its own row, so a single **domain** often yields **5, 10 or 15+ rows** — each with the **platform, full profile URL and the extracted handle/username**. Links are discovered from three sources: `<a href>` links in the HTML, the `sameAs` array in JSON-LD structured data, and `twitter:site` / `twitter:creator` meta tags. Every row also tells you *where* the link came from (`html-link`, `json-ld` or `meta-tag`), the anchor `linkText`, the homepage `<title>`, and how many profiles that domain has in total.

It's a **bulk social profile finder** and **social media link extraction API alternative** for lead generation, CRM enrichment and competitor research. Runs are pure HTTP + regex — **no headless browser, no API key, no login** — so a list of a few hundred domains produces **thousands of profile rows per run**, fast and cheap. Export to **JSON, CSV, Excel, JSONL or XML**, or pull straight from the Apify API into your CRM or outreach tooling.

## ✨ What you get

- 🔍 **19 social platforms** — Twitter/X, LinkedIn (company/personal/school), Facebook, Instagram, YouTube, TikTok, GitHub, Discord, Reddit, Medium, Twitch, Pinterest, WhatsApp, Telegram, Bluesky, Threads, Mastodon, Snapchat.
- 📄 **One row per profile** — each domain can produce many rows; a well-connected company easily yields 5–10+ social links.
- 🧩 **Handle extraction** — the username/handle/slug is pulled straight from each profile URL, ready for outreach tools.
- 🔎 **Three discovery sources** — HTML `<a>` links, JSON-LD `sameAs`, and Twitter card meta tags, with `foundIn` telling you which.
- 📝 **Context captured** — `linkText` (anchor text), `homepageTitle` (the `<title>`), and `totalProfilesFound` per domain.
- 🧹 **Smart de-duplication** — duplicate profile URLs on the same domain are removed; same-domain and known non-social hosts are excluded.
- 📤 **Export-ready** — group by `domain` or filter by `platform`; download as JSON, CSV, Excel, JSONL or XML.

## 💡 Use cases

- **Lead generation & sales prospecting** — extract social profiles from a list of company websites to find the right channels for outreach.
- **CRM & data enrichment** — append Twitter/X, LinkedIn, Instagram and YouTube URLs to CRM records and company databases in bulk.
- **Competitor research** — map competitors' social presence by scanning their domains and clustering by `platform`.
- **Brand monitoring & verification** — check that acquired brands or partner sites link to the correct, active social profiles.
- **Marketing audits** — verify every property in a brand portfolio links to its live social channels; catch broken/outdated footer links.
- **Influencer discovery** — scan niche blogrolls and resource pages to surface creators on specific platforms.
- **Per-platform list building** — filter by `platform` to build dedicated LinkedIn-company, Twitter/X or Instagram lead lists.

## 🚀 Quick start

You need a free [Apify account](https://apify.com/) and (for API/SDK use) your API token from **Settings → Integrations**. Empty input scans a built-in set of well-known sites, so you can see results immediately.

### 1. Apify Console (no code)

1. Open the **[Bulk Social Profile Extractor](https://apify.com/logiover/bulk-social-profile-extractor)** and click **Try for free**.
2. Paste your domains/URLs into **URLs / Domains** (`stripe.com` or `https://stripe.com`, both work) — or leave empty for the sample set.
3. Click **Start**, then open the **Output** tab and export to JSON / CSV / Excel. Group by `domain` to see all profiles per site.

### 2. Apify CLI

```bash
npm install -g apify-cli
apify login
apify call logiover/bulk-social-profile-extractor \
  --input='{ "urls": ["stripe.com", "github.com", "notion.so"] }'
```

### 3. API / curl

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~bulk-social-profile-extractor/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "urls": ["stripe.com", "github.com", "figma.com", "notion.so"],
        "maxConcurrency": 20
      }'
```

### 4. JavaScript (apify-client)

```bash
npm install apify-client
```

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/bulk-social-profile-extractor').call({
    urls: ['stripe.com', 'github.com', 'notion.so'],
    maxConcurrency: 20,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

### 5. Python (apify-client)

```bash
pip install apify-client
```

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/bulk-social-profile-extractor").call(run_input={
    "urls": ["stripe.com", "github.com", "notion.so"],
    "maxConcurrency": 20,
})

for row in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(row["domain"], row["platform"], row["profileUrl"])
```

> 📘 More detailed snippets: **[CLI](examples/cli.md)** · **[API / curl](examples/api-curl.md)** · **[JavaScript](examples/javascript.md)** · **[Python](examples/python.md)**

## 📥 Input

Everything is optional — leave the input empty to scan a built-in set of well-known sites. The homepage is fetched for each domain and `https://` is added if missing.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `urls` | array (string list) | built-in sample | URLs or domains to scan, one per line (`stripe.com` or `https://stripe.com`). Leave empty to scan a default set. |
| `maxResults` | integer | `1000` | Maximum number of URLs/domains to scan in this run. Caps an empty-input default run; raise it to scan your full list. |
| `maxConcurrency` | integer | `20` | How many URLs to fetch in parallel (1–100). Higher is faster. |
| `proxyConfiguration` | object | Apify Proxy on | Proxy used for the requests; recommended to avoid rate limiting on large lists. |

**Example input**

```json
{
  "urls": ["stripe.com", "vercel.com", "linear.app", "airtable.com", "cloudflare.com"],
  "maxConcurrency": 50
}
```

## 📤 Output

Each row is **one social profile found on one domain**. Sample record:

```json
{
  "domain": "stripe.com",
  "pageUrl": "https://stripe.com/",
  "platform": "Twitter / X",
  "profileUrl": "https://twitter.com/stripe",
  "handle": "stripe",
  "foundIn": "html-link",
  "linkText": "@stripe",
  "homepageTitle": "Stripe | Financial Infrastructure for the Internet",
  "totalProfilesFound": 8,
  "scanLatencyMs": 342,
  "error": null,
  "extractedAt": "2026-07-06T12:00:00.000Z"
}
```

A single domain like `stripe.com` produces one such row **per profile** — Twitter/X, LinkedIn, Instagram, YouTube, GitHub and more — each sharing the same `domain`, `homepageTitle` and `totalProfilesFound` so you can group or pivot on them.

### Output field reference

| Field | Description |
|-------|-------------|
| `domain` | The domain that was scanned |
| `pageUrl` | The actual URL fetched (after redirects) |
| `platform` | Social network name (e.g. `Twitter / X`, `LinkedIn`, `Instagram`); `null` when no profile was found |
| `profileUrl` | Full URL of the social media profile; `null` when none found |
| `handle` | Extracted username/handle from the profile URL; `null` when none found |
| `foundIn` | Where the link was discovered: `html-link`, `json-ld` or `meta-tag` |
| `linkText` | Anchor text of the discovered link, when available |
| `homepageTitle` | The `<title>` of the scanned homepage |
| `totalProfilesFound` | Number of unique social profiles found on this domain |
| `scanLatencyMs` | Time to fetch and scan the domain, in milliseconds |
| `error` | Error message if the domain could not be fetched |
| `extractedAt` | ISO 8601 timestamp of when the scan ran |

## 🔌 Integrations & automation

- **Schedule** recurring runs to keep social-profile lists fresh as you add new domains.
- **Webhooks** — trigger a downstream enrichment job or notification when a run finishes.
- **Export & sync** — push results to **Google Sheets**, **Amazon S3**, a database or a BI tool via the Apify API.
- **No-code pipelines** — connect to **Zapier, Make, n8n or Pipedream** to build automated lead-enrichment flows: feed domains in from your CRM and write profiles back out.

## 📦 Export formats

CSV · JSON · JSONL · Excel (XLSX) · XML — from the run's **Output** tab or via the Apify API/SDK.

## ❓ FAQ

### How do I extract social media links from a list of websites?
Paste your domains into **URLs / Domains** and run. The Actor fetches each homepage and returns one row per social profile found — with the platform, full URL and handle. Group by `domain` or filter by `platform`.

### Which social platforms are detected?
19 platforms: Twitter/X, LinkedIn (company, personal, school), Facebook, Instagram, YouTube, TikTok, GitHub, Discord, Reddit, Medium, Twitch, Pinterest, WhatsApp, Telegram, Bluesky, Threads, Mastodon and Snapchat.

### Is there a public social media API for this?
No single network offers an open, key-free API that returns a company's profile across every platform. This Actor works as a **social media link extraction API alternative** — it reads the site's own HTML, JSON-LD `sameAs` data and meta tags to find those profiles, with no API key.

### Can I extract social profiles without an API key or login?
Yes. The Actor uses standard HTTP GET requests to fetch homepages and finds social links in the returned HTML. No social media API credentials, account or login are required — only an Apify account.

### How do I extract LinkedIn company pages from a list of websites?
Paste your domains, run, and filter the output by `LinkedIn` in the `platform` column. Each LinkedIn company page found becomes one row with its URL and handle, ready to export to CSV.

### How accurate is the handle extraction?
The `handle` is parsed from the URL path using platform-specific patterns (e.g. `twitter.com/<handle>`, `linkedin.com/company/<handle>`). Platforms with multiple URL shapes — such as YouTube `@handle` vs `/channel/` vs `/c/` — are all handled.

### Does this work with JavaScript-rendered websites (React, Next.js)?
It fetches raw HTML and does **not** execute JavaScript. Most company homepages include social links in static HTML (footer/menu), so they're found. For JS-heavy single-page apps where links are injected at runtime, use the **[Website Contact Scraper](https://apify.com/logiover/website-contact-scraper)**, which renders pages in a headless browser.

### Can I export social profiles to CSV or JSON?
Yes — each social profile is one row with the platform, URL and handle. Download as CSV, JSON, JSONL, Excel or XML, or pull the dataset through the REST API.

### How much data can I get?
You can process thousands of domains per run and get **one row per profile per domain**, so a list of 100 companies can easily yield 500–1,000+ profile rows. Raise `maxConcurrency` (up to 100) to go faster on large lists.

### Is it legal to extract social media links from websites?
The Actor only collects publicly available links that websites already publish on their own homepages (footer, header, structured data). You are responsible for using the data in compliance with each site's terms and applicable laws such as GDPR.

## 🔗 Related actors by logiover

- 📇 **[Website Contact Scraper](https://apify.com/logiover/website-contact-scraper)** — extract emails, phones and socials from any site (renders JS pages).
- ✉️ **[Bulk Email Verifier](https://apify.com/logiover/bulk-email-verifier)** — validate email addresses in bulk (syntax, MX, deliverability).

👉 Browse all **[logiover actors on Apify Store](https://apify.com/logiover)**.

---

📄 **Documentation only** — this repository contains no Actor source code. The Bulk Social Profile Extractor runs on the Apify platform.
▶️ **Run it:** https://apify.com/logiover/bulk-social-profile-extractor
Licensed under the [MIT License](LICENSE) · © 2026 logiover
