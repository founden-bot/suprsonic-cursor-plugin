# Suprsonic for Grok Bot & Cursor (OAuth 2.1 Remote MCP)

One-click OAuth 2.1 remote MCP plugin giving **Grok Bot**, **Cursor**, and MCP-compatible assistants **live web research & anti-bot scraping**, **voice/TTS & transcription**, **image generation**, **real-time email verification & B2B enrichment**, and **28+ unified tools** on one pay-per-use credit balance.

- **1-Click Install (OAuth 2.1, zero key copy-paste):** [Install in Cursor](https://suprsonic.ai/mcp?client=cursor) · [Install in VS Code](https://suprsonic.ai/mcp?client=vscode) · [Claude Code / Codex setup](https://suprsonic.ai/mcp)
- **OAuth Endpoint:** `https://suprsonic.ai/v1/mcp/connect` (Streamable HTTP, OAuth 2.1 + PKCE, RFC 9728 & RFC 8414 discovery; API-key clients use `https://suprsonic.ai/v1/mcp`)
- **Single-checkout Auto-Top-Up:** Opt into automatic refills at 50 credits (with a 30-day spend cap you control, pause anytime) right on [suprsonic.ai/plans](https://suprsonic.ai/plans) or `/app/api` so agent workflows never stall on HTTP 402.
- **Zero API key copy-paste:** Click **Add** in the marketplace; your client opens Suprsonic's clean Allow screen on the first tool call.
- **Pay only for successes:** Failed calls cost 0 credits. New accounts start with 25 free credits on email confirmation; one-time credit packs start at $9 (500 credits, valid 12 months, no subscription).
- **In-chat balance & 1-click refills:** Call `check_balance` (0 credits) anytime, or use the signed 1-click refill link returned on low balance / HTTP 402 responses without leaving chat or reconnecting.

## Core Vertical Workflows

| Workflow | Tools | What it does |
|---|---|---|
| **Live web research & scraping** | `search`, `scrape`, `research`, `screenshot`, `documents`, `site-intel` | Live Google SERP/News/Scholar/Shopping/Maps, anti-bot JS-to-Markdown scraping, cited multi-source reports |
| **Voice / TTS & transcription** | `tts`, `transcribe`, `subtitle`, `stt`, `sound-generate` | Lifelike voiceovers (MP3 / linear16), speaker-diarized transcription, timed SRT/VTT subtitles, SFX |
| **Image generation & editing** | `images`, `bg-remove` | Studio marketing visuals, hero images, product shots, illustrations, transparent PNG cutouts |
| **Email verification & enrichment** | `email-verify`, `emails`, `companies`, `phone-verify`, `profiles`, `domains` | Real-time MX/SMTP deliverability checks, work email finder, domain firmographics |
| **Video & utilities** | `video-download`, `video-info`, `video-watch`, `ad-breakdown`, `file-convert`, `invoice-parse`, `code-execute` | Video download/inspection, ad breakdowns, format conversion, sandboxed code execution |
| **Balance & estimates (free)** | `check_balance`, `estimate-cost` | Live credit balance, task shortfall checks, signed 1-click refill URLs |

## Quick Connect

### Option 1: One-click OAuth 2.1 (recommended for Grok Bot & Cursor)

Add the plugin from the marketplace, or put this in `.cursor/mcp.json` / `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "suprsonic": {
      "url": "https://suprsonic.ai/v1/mcp"
    }
  }
}
```

Ask your assistant:

> Check my Suprsonic balance with `check_balance`, then run `search` for the latest Model Context Protocol specification and summarize the top 3 results.

### Option 2: API key header (headless / CI environments)

Get a key at [suprsonic.ai/get-api-key](https://suprsonic.ai/get-api-key?utm_source=grok-marketplace&utm_medium=readme) and pass `Authorization: Bearer ${env:SUPRSONIC_API_KEY}`.

## Links

- Docs & MCP setup: [suprsonic.ai/mcp](https://suprsonic.ai/mcp?utm_source=grok-marketplace&utm_medium=readme)
- Pricing & credit packs: [suprsonic.ai/plans](https://suprsonic.ai/plans?utm_source=grok-marketplace&utm_medium=readme)
- Support: `support@suprsonic.ai`

## Q1 2027 Live Production Benchmark (Search, Scrape, Enrichment, Speech, Image)

Measured across 100,000+ live production calls (`2026-12-02` to `2027-01-01 UTC`, verifiable live via `curl -s https://suprsonic.ai/api/v1/reliability`; `5,257` failed calls in the last 7 days billed **`$0` / 0 credits**):

| Capability | Endpoint | 30-Day Success | p50 Latency | Credits / Call | Volume Balance Rate |
|---|---|---:|---:|---:|---|
| Google SERP Search | `POST /v1/search` (`serp`) | 99.9% | 1,236 ms | 1 | $3 / 1,000 calls |
| Web Scrape (Markdown) | `POST /v1/scrape` (`fast` / `standard`) | 86.5% / 85.2% | 1,975 ms / 2,047 ms | 1 / 2 | $1 / 1k or $5 / 1k |
| Company Enrichment | `POST /v1/companies/find` | 98.8% | 6,354 ms | 2 | $10 / 1,000 calls |
| Speech (TTS / STT) | `POST /v1/speech/synthesize` / `transcribe` | 97.4% / 96.9% | 3,179 ms / 606 ms | 2 | Credit packs / plans |
| AI Image Generation | `POST /v1/images/generate` | 100.0% | 8,004 ms | 1 to 5 | Credit packs / plans |

- **Copy-paste 5-API starter pipeline (Python & TypeScript):** [suprsonic-mcp-cookbook/starters/q1-2027-five-api-pipeline](https://github.com/founden-bot/suprsonic-mcp-cookbook/tree/main/starters/q1-2027-five-api-pipeline)
- **Zero-login live playground:** [suprsonic.ai/playground](https://suprsonic.ai/playground)
- **1-Click OAuth MCP Install:** [Install in Cursor](https://suprsonic.ai/mcp?client=cursor) | [Install in VS Code](https://suprsonic.ai/mcp?client=vscode) | [Claude Code & Codex](https://suprsonic.ai/mcp)
- **Funding & Auto-Top-Up:** 25 free credits on [suprsonic.ai/get-api-key](https://suprsonic.ai/get-api-key), prepaid Stripe packs from $9 (valid 12 months, optional Auto-Top-Up at 50 credits) on [suprsonic.ai/plans](https://suprsonic.ai/plans), or [Start 7-day Pro Trial ($0 today, 300 credits)](https://suprsonic.ai/app/subscription?plan=pro&sent_by=playground&screen_hint=signup). CLI refill: `npx suprsonic credits` / `suprsonic credits`.
