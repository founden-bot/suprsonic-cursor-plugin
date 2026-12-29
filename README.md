# Suprsonic for Cursor

Search the web, read a page as Markdown, take screenshots or transcribe a recording from Cursor.
[Suprsonic](https://suprsonic.ai/mcp?utm_source=cursor-plugin&utm_medium=readme) hosts the MCP server. You can connect it directly today.

## Connect Cursor

[Get a Suprsonic API key](https://suprsonic.ai/get-api-key?utm_source=cursor-plugin&utm_medium=readme).
Save it when it appears. Eligible new accounts get 25 free credits after email confirmation.

Set `SUPRSONIC_API_KEY` in the environment Cursor starts with. Keep the key out of your repository and chat.
Add this entry to `.cursor/mcp.json` in a project or `~/.cursor/mcp.json` for all your projects.
If you have other servers, merge the `suprsonic` entry into your existing `mcpServers` object.

```json
{
  "mcpServers": {
    "suprsonic": {
      "url": "https://suprsonic.ai/v1/mcp",
      "headers": { "Authorization": "Bearer ${env:SUPRSONIC_API_KEY}" }
    }
  }
}
```

Open Cursor's MCP settings, enable `suprsonic` and ask the agent to do one search.

> Use the Suprsonic search tool once, in serp mode, to find the official MCP specification. Return the first three results with their URLs.

A successful search in that mode costs 1 credit or $0.003 from a prepaid API balance that covers the call.

The [plugin](.cursor-plugin/plugin.json) also includes a [skill](skills/suprsonic/SKILL.md) for choosing tools.
If you install the plugin from this repository, set its `SUPRSONIC_API_KEY` variable under **Plugins** → **Configure**.
Use just one connection so the tools appear once.

## Check the connection

Seeing the tool list only confirms that Cursor reached the server. To check the saved key for free, set
`SUPRSONIC_API_KEY` in your terminal and run this command.

```bash
curl -sS https://suprsonic.ai/v1/account \
  -H "Authorization: Bearer ${SUPRSONIC_API_KEY:?Set SUPRSONIC_API_KEY first}"
```

Check for `success: true` and look under `data` for `credits` and `balance_usd`. Keep this response private.
A 401 means the server did not accept the key. If you lost the original key, [create a replacement](https://suprsonic.ai/get-api-key?utm_source=cursor-plugin&utm_medium=readme).

To try the same single search from a terminal, run the command below. This is a separate billable call on success.

```bash
curl -sS https://suprsonic.ai/v1/mcp \
  -H "Authorization: Bearer ${SUPRSONIC_API_KEY:?Set SUPRSONIC_API_KEY first}" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"search","arguments":{"query":"official MCP specification","mode":"serp","num_results":3}}}'
```

Look for search results in `result.content` and `isError: false`. If the tool reports an error, read its message before retrying.
If you just paid, check `/v1/account` again before starting another checkout.

## What it costs

Successful calls draw on the account you connected. One-time credit packs are valid for 12 months.
The [Starter Pack](https://suprsonic.ai/get-api-key?buy_pack=starter_500&utm_source=cursor-plugin&utm_medium=readme) is $9 for 500 credits.

- [Pro Pack](https://suprsonic.ai/get-api-key?buy_pack=pro_99&utm_source=cursor-plugin&utm_medium=readme) costs $99 for 9,000 credits.
- [Growth Pack](https://suprsonic.ai/get-api-key?buy_pack=volume_250&utm_source=cursor-plugin&utm_medium=readme) costs $250 for 23,000 credits.
- For calls priced per 1,000, you can fund a prepaid dollar balance
  ([$100](https://suprsonic.ai/get-api-key?buy_pack=balance_100&utm_source=cursor-plugin&utm_medium=readme),
  [$250](https://suprsonic.ai/get-api-key?buy_pack=balance_250&utm_source=cursor-plugin&utm_medium=readme) or
  [$500](https://suprsonic.ai/get-api-key?buy_pack=balance_500&utm_source=cursor-plugin&utm_medium=readme)). Other tools still need credits.

[Compare all packs and rates](https://suprsonic.ai/plans?utm_source=cursor-plugin&utm_medium=readme).

## Tools

| Tool | What it does |
|---|---|
| `search` | Google results (web, News, Scholar, Shopping, Maps places and reviews), or a written answer with citations |
| `scrape` | Read a web page as Markdown or HTML, including pages rendered with JavaScript |
| `screenshot` | A rendered screenshot of a page |
| `research` | Multi-step research into a report with its sources |
| `companies` | A company's details from its domain |
| `emails`, `email-verify` | Find a work email, check whether an address takes mail |
| `profiles`, `phones`, `phone-verify` | Professional profiles, direct numbers, phone checks |
| `site-intel` | WHOIS, DNS, SSL, tech stack, email security and subdomains of a domain |
| `transcribe`, `stt`, `subtitle` | Transcripts with speakers and timestamps (audio, video, YouTube), SRT or VTT |
| `tts`, `sound-generate` | Speech from text, sound effects |
| `images`, `bg-remove` | Images from a prompt, backgrounds removed |
| `documents`, `invoice-parse`, `file-convert` | Structured data from pages and documents, file conversion |
| `code-execute` | Run code in a sandbox. Requires a qualifying paid pack or card-backed plan |
| `video-info`, `video-download` | A video's details and a download link |
| `domains` | Domain name ideas checked for availability |
| `sms` | SMS or WhatsApp messages (the skill has the agent confirm each one with you first) |

[See tool parameters and prices](https://suprsonic.ai/llms.txt).

## Support

Email [support@suprsonic.ai](mailto:support@suprsonic.ai) or open an issue in this repository.

## License

MIT

## Keyless Pay-Per-Call for Autonomous Agents (x402 & Stripe MPP)

Prefer zero signup and zero API keys for autonomous agents? All 26 Suprsonic capabilities (Google Search & Maps, JS web scrape, screenshots, B2B email/company enrichment, PDF/invoice extraction, TTS, transcription, images, background removal, and code execution) also accept instant per-call USDC payments at `$0.01-$0.09/call` over **x402 v2 (Base USDC, Coinbase CDP Bazaar)** and **Stripe MPP (Tempo USDC.e)** with settle-after-call protection (failed upstream calls are never settled):

```bash
npx mppx https://suprsonic.ai/api/pay/search -X POST -H "Content-Type: application/json" \
  -d '{"query": "latest AI agent frameworks", "mode": "serp"}'
```

Docs & machine discovery: [suprsonic.ai/pay-per-call](https://suprsonic.ai/pay-per-call) | [OpenAPI](https://suprsonic.ai/openapi.json) | [.well-known/x402](https://suprsonic.ai/.well-known/x402) | [llms.txt](https://suprsonic.ai/llms.txt)

New media pay-per-call routes live alongside search/scrape: `POST https://suprsonic.ai/api/pay/video-download` ($0.08), `POST https://suprsonic.ai/api/pay/subtitle` ($0.04), and `POST https://suprsonic.ai/api/pay/stt` ($0.03): wait-free via x402 (Base USDC) or Stripe MPP (Tempo USDC.e).

### Official Integrations & Agent Protocols
- **Official n8n Verified Community Node** (approved for n8n Cloud and self-hosted): search **Suprsonic** (`n8n-nodes-suprsonic`) in n8n or download ready-to-import workflow JSON blueprints at [suprsonic.ai/integrations/n8n](https://suprsonic.ai/integrations/n8n).
- **Official Make.com App** (approved and live across all Make zones): search **Suprsonic** in Make's scenario builder ([setup guide](https://suprsonic.ai/integrations/make)).
- **Remote MCP Server**: `https://suprsonic.ai/v1/mcp` (OAuth 2.1 / API key; Official MCP Registry: `ai.suprsonic/mcp`).
- **Keyless x402 / MPP MCP Server**: `POST https://suprsonic.ai/api/pay/mcp` (no signup or API key; `initialize` & `tools/list` free, unpaid `tools/call` returns HTTP 402 Base USDC / Tempo USDC.e).
- **A2A v0.3 Agent Endpoint**: `https://suprsonic.ai/a2a` (`/.well-known/agent-card.json`, verified on A2A Registry & Agentry).
- **26 Keyless HTTP 402 Endpoints**: `$0.01-$0.09/call` via x402 (Base USDC) and Stripe MPP ([catalog](https://suprsonic.ai/pay-per-call) | [x402 v2 Bazaar](https://suprsonic.ai/discovery/resources)).

## December 2026 Developer Guides & Benchmarks

- [Best Unified APIs for AI Agents in 2026 (One Key)](https://suprsonic.ai/articles/best-unified-apis-for-ai-agents-in-2026-one-key)
- [How to Download YouTube, TikTok, Instagram & Facebook Videos with an API (2026)](https://suprsonic.ai/articles/how-to-download-youtube-tiktok-facebook-videos-api-2026)
- [How to Scrape JavaScript & Anti-Bot Websites to Markdown with an API (2026)](https://suprsonic.ai/articles/how-to-scrape-javascript-websites-to-markdown-api-2026)
- [How to Verify Emails in Real Time & Bulk with a Pay-As-You-Go API (2026)](https://suprsonic.ai/articles/how-to-verify-emails-with-pay-as-you-go-api-2026)
- [How to Screenshot Anti-Bot Protected Websites with an API (2026)](https://suprsonic.ai/articles/how-to-screenshot-anti-bot-protected-websites-api-2026)
- [How to Search Google SERPs, News & Maps Places with a Pay-As-You-Go API (2026)](https://suprsonic.ai/articles/how-to-search-google-serps-and-maps-with-api-2026)

## Live Browser Tools, 17 Agent Skills & Workflow Templates (Suprsonic)

Test every capability interactively in the browser or drop straight into Claude Code, Cursor, n8n, Make.com, or keyless x402 / Stripe MPP:

- **All 28 Unified APIs & Free API Key (25 credits, no card):** [suprsonic.ai/apis](https://suprsonic.ai/apis) · [suprsonic.ai/get-api-key](https://suprsonic.ai/get-api-key)
- **Live Browser Tools (CSV/JSON export, $0 on failures):** [Deep Research](https://suprsonic.ai/deep-research) · [Structured JSON Extractor](https://suprsonic.ai/json-extractor) · [File Converter (17 formats)](https://suprsonic.ai/file-converter) · [People Enrichment](https://suprsonic.ai/people-enrichment) · [Company Enrichment](https://suprsonic.ai/company-enrichment) · [Google Maps Scraper](https://suprsonic.ai/google-maps-scraper) · [Invoice OCR](https://suprsonic.ai/invoice-parser) · [Background Remover](https://suprsonic.ai/background-remover) · [Text to Speech](https://suprsonic.ai/text-to-speech) · [AI Image Generator](https://suprsonic.ai/ai-image-generator) · [Sound Effects](https://suprsonic.ai/sound-effects-generator) · [Domain Checker](https://suprsonic.ai/domain-checker)
- **17 Ready-to-Use Agent Skills (Claude Code / Cursor / Codex):** [github.com/founden-bot/suprsonic-skills](https://github.com/founden-bot/suprsonic-skills)
- **12 Importable n8n Workflow Templates & Verified Node (`n8n-nodes-suprsonic`):** [github.com/founden-bot/n8n-suprsonic-workflows](https://github.com/founden-bot/n8n-suprsonic-workflows) · [suprsonic.ai/integrations/n8n](https://suprsonic.ai/integrations/n8n)
- **20+ Interactive Hugging Face Spaces:** [huggingface.co/suprsonic](https://huggingface.co/suprsonic)
