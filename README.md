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
