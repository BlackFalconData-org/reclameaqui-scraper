# ReclameAqui Scraper

Extract consumer complaints and company reputation data from [ReclameAqui](https://reclameaqui.com.br), Brazil's complaint site. Get complaint threads with the company's replies, plus reputation scores and response rates per company.

**[ReclameAqui Scraper on Apify →](https://apify.com/blackfalcondata/reclameaqui-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Incremental mode** — Only get new or changed records since your last run. Content hash per record — no duplicates, no re-processing.

**Change classification** — Optionally include unchanged and expired records as well as new and changed ones.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Description truncation** — Limit the description length per record to reduce output size.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Use consistent field names to compare records across runs.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured records from ReclameAqui on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor records, track trends, and analyze market dynamics with structured, deduplicated data from ReclameAqui.

**Change monitoring**
Use incremental mode to monitor new and changed records across scheduled runs.

**AI / LLM training data**
Structured JSON per record is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "companies": [
    "nubank"
  ],
  "scrapeComplaints": true,
  "includeInteractions": true,
  "statusFilter": [
    "LATEST"
  ],
  "maxComplaintsPerCompany": 20
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `companies` | array | — | Companies to scrape — each entry can be a ReclameAqui **slug** (`nubank`), a full company **URL** (`https://www.reclameaqui.com.br/empresa/nubank/`), or a company **name** (`Nubank`). Names and URLs are resolved automatically. |
| `searchQueries` | array | `[]` | Free-text complaint searches across the whole platform (e.g. `atraso entrega`, `cobrança indevida`). Returns matching complaints from any company. Use instead of, or alongside, `companies`. |
| `maxComplaintsPerCompany` | integer | `100` | Cap complaints pulled per company (or per search query). 0 = unlimited for companies; free-text searches cap at 200 per query. |
| `maxItems` | integer | `0` | Hard cap across all records (companies + complaints). 0 = unlimited. |
| `startUrls` | array | — | One or more direct search or listing detail URLs to process. When set, other search filters are ignored. |
| `statusFilter` | array | `["LATEST"]` | Which complaint buckets to pull. `LATEST` = all recent complaints. |
| `dateFrom` | string | — | Only complaints created on or after this date (YYYY-MM-DD). |
| `dateTo` | string | — | Only complaints created on or before this date (YYYY-MM-DD). |
| `includeCompanyProfile` | boolean | `true` | Emit one company record per company with reputation score, RA status, response/resolution/recommendation rates, complaint counts by period, segment ranking, top problems, CNPJ and contacts. |
| `scrapeComplaints` | boolean | `true` | Emit complaint records for each company / search query. |
| `includeInteractions` | boolean | `true` | Enrich each complaint with the complete back-and-forth thread (company answers + consumer replies + final evaluation) and structured category/problem/product taxonomy. Turn off for a faster, lighter pull. |
| `extractContacts` | boolean | `true` | Mine emails, phones, URLs and social profiles from complaint bodies and company info. |
| `compact` | boolean | `false` | Emit a slim subset of fields (ids, headline reputation, complaint status) for lighter datasets. |
| `descriptionFormat` | enum | `"all"` | Which complaint description variants to keep: all (text + HTML + Markdown), plain text only, HTML only, or Markdown only. |
| `excludeEmptyFields` | boolean | `false` | Drop null / empty fields from every record for a leaner dataset. |
| `descriptionMaxLength` | integer | `0` | Truncate complaint description / text to this many characters (0 = no limit). |
| `incrementalMode` | boolean | `false` | Track complaints across runs and classify each as NEW / UPDATED / UNCHANGED / REAPPEARED / EXPIRED. Only changed complaints are emitted by default. |
| `stateKey` | string | — | Override the automatic incremental state key (advanced — share state across runs). |
| `emitUnchanged` | boolean | `false` | In incremental mode, also emit complaints with no changes. |
| `emitExpired` | boolean | `false` | In incremental mode, emit complaints that disappeared from the source (only when full coverage is proven). |
| `notifyOnlyChanges` | boolean | `false` | Only notify on changed records (incremental mode). |
| `notificationLimit` | integer | `5` | Max records included per notification. |
| `telegramToken` | string | — | Send a summary of new records to Telegram. |
| `telegramChatId` | string | — | Target Telegram chat ID. |
| `discordWebhookUrl` | string | — | Post a summary to Discord. |
| `slackWebhookUrl` | string | — | Post a summary to Slack. |
| `whatsappPhoneNumberId` | string | — | WhatsApp Cloud API sender phone number ID. |
| `whatsappAccessToken` | string | — | WhatsApp Cloud API token. |
| `whatsappTo` | string | — | Recipient phone number in international format. |
| `webhookUrl` | string | — | POST new records to any webhook (n8n, Make, Zapier). |
| `webhookHeaders` | object | — | Optional headers for the generic webhook. Note: stored with your run input — avoid embedding long-lived secrets where a per-request token works. |
| `appConnector` | string | — | Optional. Pick a connected app under Settings → API & Integrations to receive your results. Notion is supported today (a run-summary page); other MCP connectors are best-effort as Apify expands its catalog. |
| `mcpIssueTeam` | string | — | Only when the connected app is an issue tracker: the team (name or ID) the summary issue is created under, if that app requires one. |

---

## Output fields

The full schema lists 64 fields. Output depends on your settings and the data available for each record.

- `recordType`
- `source`
- `scrapedAt`
- `companyId`
- `legacyId`
- `shortname`
- `name`
- `fantasyName`
- `companyUrl`
- `website`
- `finalScore`
- `consumerScore`
- `reputationLabel`
- `raStatus`
- `hasStamp`
- `isRA1000`
- `ravLabel`
- `hasVerificada`
- `mainSegment`
- `mainSegmentShortname`
- `secondarySegments`
- `segmentRankingPosition`
- `segmentRankingLabel`
- `segmentRankingName`
- `complaintsTotal`
- `complaints6Months`
- `complaints12Months`
- `complaints30Days`
- `responseRate`
- `resolutionRate`
- `recommendationRate`
- `avgResponseTimeSeconds`
- `avgResponseTimeHuman`
- `totalAnswered`
- `totalNotAnswered`
- `totalEvaluated`
- `scoreTrend`
- `complaintVolumeTrend`
- `statusDistribution`
- `memberSince`
- `description`
- `documents`
- `phones`
- `emails`
- `city`
- `state`
- `mainProblems`
- `subBrands`
- `competitors`
- `extractedEmails`
- `extractedPhones`
- `extractedUrls`
- `socialProfiles`
- `companySlug`
- `title`
- `status`
- `statusLabel`
- `interactionsCount`
- `created`
- `url`
- `solved`
- `evaluated`
- `userCity`
- `userState`

---

## Sample output

One object per record. Example record:

```json
{
  "recordType": "company",
  "source": "ReclameAqui",
  "scrapedAt": "2026-06-09T15:20:44.025Z",
  "companyId": "88850",
  "legacyId": 88850,
  "shortname": "nubank",
  "name": "Nubank",
  "fantasyName": "Nubank",
  "companyUrl": "https://www.reclameaqui.com.br/empresa/nubank/",
  "website": "http://www.nubank.com.br",
  "finalScore": 8.7,
  "consumerScore": 7.63
}
```

*Truncated — this record has 53 fields. See Output fields for the complete list.*

**[Try ReclameAqui Scraper now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/reclameaqui-scraper?fpr=1h3gvi)**

---

## Pricing

The table below lists the chargeable events.

| Event | Price (USD) |
| --- | --- |
| Actor Start | $0.005 |
| Complaint record | $0.01 |
| Company reputation record | $0.02 |

See the [actor on Apify](https://apify.com/blackfalcondata/reclameaqui-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How do I scrape ReclameAqui?**
Use this actor on Apify to extract structured data from reclameaqui.com.br. Configure your search query and filters in the input, then click Start — no coding required.

**How do I get ReclameAqui data as JSON, CSV, or Excel?**
The actor writes each record to Apify's dataset. Download as JSON, CSV, or Excel from the Console, stream via the API, or push to Make, Zapier, Airbyte, or Keboola.

**Is it legal to scrape ReclameAqui?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check ReclameAqui's terms of service for your specific use case.

**How much does it cost?**
Check the pricing table and the current Store listing for all applicable charges, including any start fee.

**How does incremental mode work?**
Each record gets a content hash. On subsequent runs, only new or changed records are emitted — saving time, compute, and storage. Expired records can be included too.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

[Browse all Black Falcon Data actors →](https://apify.com/blackfalcondata?fpr=1h3gvi)

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [ReclameAqui Scraper](https://apify.com/blackfalcondata/reclameaqui-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026-12*
