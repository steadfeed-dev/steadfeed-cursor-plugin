# Steadfeed for Cursor

Free, open-source Cursor plugin that adds Steadfeed's website audit tools to the Cursor agent. The plugin itself is free. Each tool run uses **your own Apify account** and is billed there at normal pay-per-use prices.

Two servers are included:

- **Site Audit** — structured data and AI readiness, accessibility, tech stack, PageSpeed, AI crawler access, page-change monitoring, and pay-transparency checks, plus a one-call AI visibility report.
- **AI Visibility** — a focused set of the same AI-visibility tools, including the one-call report.

## Setup

1. Install the plugin from the Cursor Marketplace (or, while testing, from this repository).
2. Create a free [Apify](https://apify.com) account if you do not already have one, then create an API token under [Console → Settings → API & Integrations](https://console.apify.com/settings/integrations).
3. In Cursor, open **Plugins → Configure** for Steadfeed and paste that token into **Apify API token**. Cursor sends it as a bearer token to the hosted servers. Do not put the token in this repository or in chat.
4. Start a chat and try one of the example prompts below.

The free Apify plan's monthly credit covers well over a hundred typical reports.

## Example prompts

- "Give me an AI visibility report for example.com and explain the top 3 fixes."
- "Audit https://example.com and https://example.com/pricing for structured data and AI readiness, then tell me the three highest-impact fixes."
- "Can AI crawlers read our site? Check example.com."
- "Run an accessibility check on our checkout and landing pages and group the issues by severity."
- "Watch these 5 competitor pricing pages and tell me what meaningfully changed since last time."
- "Is our structured data good enough for AI search? Check these 3 pages."

## What each tool does

### Site Audit (`plugin-steadfeed-site-audit`)

| Tool | What it does |
|---|---|
| `ai_visibility_report` | One call: can AI assistants reach, read, and understand this site? Returns a plain-English summary, a 0–100 readiness score, and prioritized fixes. |
| `check_ai_search_visibility` | Ask ChatGPT and/or Perplexity your buyers' questions and measure whether your brand is named. Needs your own OpenAI or Perplexity key. |
| `audit_schema_ai_readiness` | JSON-LD, Open Graph, canonical, llms.txt, and AI-crawler robots cues. |
| `audit_accessibility` | axe-core WCAG 2.x checks on static HTML. |
| `detect_tech_stack` | CMS, frameworks, analytics, tags, and CDN. |
| `audit_pagespeed` | Lighthouse via Google PageSpeed Insights. Needs your free Google API key for bulk runs. |
| `audit_ai_crawler_access` | Whether ChatGPT, Perplexity, Claude, Apple, and Google AI crawlers can reach the site. |
| `monitor_page_changes` | New, unchanged, or changed pages, with a plain-words summary and noise filtering. |
| `monitor_pay_transparency` | Check job postings for pay-range disclosure issues, for human review. |

### AI Visibility (`plugin-steadfeed-ai-visibility`)

| Tool | What it does |
|---|---|
| `ai_visibility_report` | The one-call report for a site. Start here. |
| `audit_ai_crawler_access` | Detail on each AI crawler. |
| `audit_schema_ai_readiness` | Detail on structured data per page. |
| `check_ai_search_visibility` | Ask ChatGPT or Perplexity buyer questions and measure brand mentions (your own AI key). |
| `audit_pagespeed` | PageSpeed for many URLs (your free Google key). |
| `audit_accessibility` | WCAG checks for many URLs. |
| `detect_tech_stack` | Tech stack for many sites. |

If you only care about AI visibility, the AI Visibility server is enough. Site Audit includes those tools plus page-change and pay-transparency checks.

## Honesty

Only **public pages** are checked. Nothing logs in, bypasses paywalls, or bypasses bot protection. Results are informational: they are not a legal compliance certificate, a ranking prediction, or a guarantee of AI-search citations.

## Cost

The plugin is free. Usage is billed to your Apify account:

- A typical homepage AI visibility report is about $0.025–$0.03.
- Single-purpose tools add a small server fee ($0.001 per call, or $0.01 for `ai_visibility_report`) plus the underlying page checks (about $0.002–$0.02 per page, depending on the tool).
- Each call has a hard spend cap (minimum $0.05). You can raise it up to $5 with `maxCostUsd`.
- Optional AI-answer checks also use your own OpenAI or Perplexity key.

## Privacy

- Your Apify token is set in Cursor under Plugins → Configure. This plugin does not store or ship any token.
- Tools run in your own Apify account. You can see every run and every charge in the Apify console.
- Optional API keys (OpenAI, Perplexity, Google) are passed to Apify as secret input for that call only and are never returned.
- Nothing is stored beyond your own Apify run data.
- The hosted servers do not log in to the sites they check.

## Support

Questions or problems: [hello@getsteadfeed.com](mailto:hello@getsteadfeed.com)

Homepage: [getsteadfeed.com](https://getsteadfeed.com)

Not affiliated with Apify, Google, or any AI vendor.

## License

[MIT](LICENSE)
