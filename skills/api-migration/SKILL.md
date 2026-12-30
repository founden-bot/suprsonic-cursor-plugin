---
name: suprsonic-api-migration
description: Migrate SerpAPI, Tavily, Firecrawl, ZeroBounce, Hunter, People Data Labs, and BuiltWith codebases to Suprsonic in one line.
---

# Suprsonic Drop-In API Migration Skill for Cursor

Use this skill whenever the user wants to replace or consolidate paid web-search, scraping, email verification, tech-stack, or B2B enrichment APIs (SerpAPI, Tavily, Firecrawl, ZeroBounce, Hunter.io, People Data Labs, BuiltWith, Exa, Apify) onto one Suprsonic API key (`SUPRSONIC_API_KEY`).

## Python (`suprsonic>=0.3.27`)

Install:
```bash
pip install "suprsonic>=0.3.27"
```

Replace vendor imports directly:
```python
from suprsonic import GoogleSearch, TavilyClient, FirecrawlApp
```

- `GoogleSearch({"engine": "google", "q": "..."}).get_dict()` routes to `https://suprsonic.ai/v1/serpapi/search.json` ($3/1k web SERP, $6/1k Maps from prepaid balance).
- `TavilyClient().search("...")` and `.extract(["..."])` route to `https://suprsonic.ai/v1/tavily/*`.
- `FirecrawlApp().scrape_url("https://...")` routes to `https://suprsonic.ai/v1/firecrawl/v1/scrape` ($1/1k fast, $5/1k JS anti-bot).

## Base URL Drop-Ins (Any Language)

| Legacy Vendor | Suprsonic Base URL | Guide |
| --- | --- | --- |
| SerpAPI | `https://suprsonic.ai/v1/serpapi` | https://suprsonic.ai/switch/serpapi |
| Tavily | `https://suprsonic.ai/v1/tavily` | https://suprsonic.ai/switch/tavily |
| Firecrawl | `https://suprsonic.ai/v1/firecrawl` | https://suprsonic.ai/switch/firecrawl |
| ZeroBounce | `https://suprsonic.ai/v1/email-validation` | https://suprsonic.ai/switch/email-validation |
| BuiltWith | `https://suprsonic.ai/v1/builtwith` | https://suprsonic.ai/switch/builtwith |
| People Data Labs | `https://suprsonic.ai/v1/pdl` | https://suprsonic.ai/switch/people-data-labs |

## Billing & Error Handling

- New accounts get 25 free credits (no card) via `npx suprsonic login` or `uvx suprsonic login` or https://suprsonic.ai/get-api-key.
- Failed calls cost 0 credits.
- Prepaid credit packs start at $9 for 500 credits (valid 12 months, no subscription); Pro plan starts with a 7-day free trial ($29/mo after).
- On HTTP 402, `SuprsonicError.alternative_action` contains a signed 1-click Stripe top-up link.
