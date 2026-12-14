# Suprsonic for Cursor

Give Cursor's agent live data from the web and a few media steps, through
[Suprsonic](https://suprsonic.ai/mcp?utm_source=cursor-plugin&utm_medium=readme)'s hosted MCP server on one API key:
Google results, pages read as Markdown, screenshots, researched reports, company details, work emails found and
verified, phone checks, a website's tech stack and WHOIS, transcripts, speech and images.

The plugin adds:

- **The Suprsonic MCP server** (`https://suprsonic.ai/v1/mcp`, 26 tools), authenticated with your key.
- **A skill** (`skills/suprsonic`) that tells the agent which tool fits which job, to start with the cheapest one,
  and what to do when a call fails.

## Set it up

1. Get a key at [suprsonic.ai/get-api-key](https://suprsonic.ai/get-api-key?utm_source=cursor-plugin&utm_medium=readme).
   It starts with `omk_` and comes with 25 free credits once your email is confirmed. No card is needed.
2. Install **Suprsonic** from the Cursor Marketplace.
3. Set the plugin's `SUPRSONIC_API_KEY` variable to your key (Cursor's dashboard, **Plugins**, then **Configure** on
   Suprsonic). The key is stored by Cursor, never in this repository, and is sent only to `suprsonic.ai`.

Then ask the agent things like:

- "Read the latest Next.js release notes and tell me what changes for our app router code."
- "Take a screenshot of our deployed /pricing page on mobile width."
- "What stack does linear.app run on?"
- "Transcribe this YouTube talk and summarise the parts about caching."

### Without the Marketplace

Add the same server to `.cursor/mcp.json` in a project (or `~/.cursor/mcp.json`) and export `SUPRSONIC_API_KEY`:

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

## Tools

| Tool | What it does |
|---|---|
| `search` | Google results (web, News, Scholar, Shopping, Maps places and reviews), or a written answer with citations |
| `scrape` | Any page as Markdown or HTML, JavaScript-rendered and bot-protected pages included |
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
| `code-execute` | Code run in a sandbox |
| `video-info`, `video-download` | A video's details and a download link |
| `domains` | Domain name ideas checked for availability |
| `sms` | SMS or WhatsApp messages (the skill has the agent confirm each one with you first) |

The full list with parameters and prices: [suprsonic.ai/llms.txt](https://suprsonic.ai/llms.txt).

## What it costs

A call is charged only when it succeeds, from credits you buy once: no subscription, and credits never expire.
After the 25 free credits:

- [Pro Pack, $99](https://suprsonic.ai/get-api-key?buy_pack=pro_99&utm_source=cursor-plugin&utm_medium=readme): 9,000 credits.
- [Growth Pack, $250](https://suprsonic.ai/get-api-key?buy_pack=volume_250&utm_source=cursor-plugin&utm_medium=readme): 23,000 credits.
- Or a prepaid dollar balance that pays each call at its per-1,000 price
  ([$100](https://suprsonic.ai/get-api-key?buy_pack=balance_100&utm_source=cursor-plugin&utm_medium=readme),
  [$250](https://suprsonic.ai/get-api-key?buy_pack=balance_250&utm_source=cursor-plugin&utm_medium=readme),
  [$500](https://suprsonic.ai/get-api-key?buy_pack=balance_500&utm_source=cursor-plugin&utm_medium=readme)).

Every pack and price: [suprsonic.ai/plans](https://suprsonic.ai/plans?utm_source=cursor-plugin&utm_medium=readme).

## Test it

With `SUPRSONIC_API_KEY` exported, this lists the server's tools (it is the call Cursor makes when the plugin starts):

```bash
curl -s https://suprsonic.ai/v1/mcp \
  -H "Authorization: Bearer $SUPRSONIC_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

## Support

Email [support@suprsonic.ai](mailto:support@suprsonic.ai) or open an issue in this repository.

## License

MIT
