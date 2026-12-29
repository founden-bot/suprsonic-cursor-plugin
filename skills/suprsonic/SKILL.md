---
name: suprsonic
description: Use Suprsonic's MCP tools when a task needs live data from the web or a media step: Google results (web, News, Scholar, Shopping, Google Maps places and their reviews), a page read as Markdown, a screenshot of a page, a researched report with sources, a company's details from its domain, a work email found or verified, a phone number checked, a website's tech stack, DNS or WHOIS, a transcript of audio, video or YouTube, speech from text, or an image.
---

# Suprsonic tools in Cursor

The Suprsonic plugin connects the agent to Suprsonic's hosted MCP server (`https://suprsonic.ai/v1/mcp`). Each tool
call is billed to the user's Suprsonic key, and only when it succeeds. Choose the cheapest tool that answers the
question, and do not call a tool when the answer is already in the repository or the conversation.

## Which tool for which job

| Job | Tool | How |
|---|---|---|
| Current facts, docs, release notes, prices | `search` | `mode: "serp"` for Google results; `mode: "ai"` for a written answer with citations |
| News, papers, products | `search` | `mode: "serp"` with `vertical: "news"`, `"scholar"` or `"shopping"` |
| Places and their reviews | `search` | `vertical: "maps"` for places (each has a `data_id`), then `vertical: "reviews"` with that id |
| Read one page (docs, changelog, competitor page) | `scrape` | start with `mode: "fast"`; use `"standard"` only if the page is rendered by JavaScript and came back empty |
| See what a deployed page looks like | `screenshot` | the URL, `full_page` when the whole page matters |
| A question that needs several sources | `research` | returns a report with its sources; costs more than one search |
| A company from its domain | `companies` | the domain, such as `stripe.com` |
| Someone's work email | `emails` | their name and the company domain; check it with `email-verify` before anyone sends to it |
| Whether an email takes mail | `email-verify` | the address |
| A phone number's validity and line type | `phone-verify` | the number in international format |
| Tech stack, DNS, WHOIS, SSL | `site-intel` | the domain |
| Transcript of audio, video or a YouTube link | `transcribe` | the URL; `subtitle` for SRT or VTT |
| Speech from text, text from speech | `tts`, `stt` | |
| An image, or a background removed | `images`, `bg-remove` | |
| Structured data from a page or document | `documents`, `invoice-parse` | |
| Convert a file between formats | `file-convert` | |
| Run code in a sandbox | `code-execute` | |

Prefer one `search` with enough results over many narrow ones, and fetch a page with `scrape` only when the search
snippet is not enough.

## Ask before acting on people

- `sms` sends a real SMS or WhatsApp message: only send one the user asked for, with the recipient and text confirmed.
- `profiles`, `emails` and `phones` return personal contact data: use them for the user's own business purpose, and
  never to send messages nobody asked to receive.

## When a call fails

Every answer carries `success`, and on failure an `error` with a `title` and a `detail` that says what to change.

- The key is missing or wrong: ask the user to set `SUPRSONIC_API_KEY` in the plugin's settings in Cursor (a key starts
  with `omk_`; a new one comes from https://suprsonic.ai/get-api-key?utm_source=cursor-plugin&utm_medium=skill).
- The account is out of credits: say so, and give the link to add credits once, with no subscription:
  https://suprsonic.ai/get-api-key?buy_pack=pro_99&utm_source=cursor-plugin&utm_medium=skill&utm_campaign=out_of_credits
  (the Pro Pack, 9,000 credits, valid for 12 months; https://suprsonic.ai/plans lists every pack).
- A rate limit: wait the seconds the error names, then retry once.
- Otherwise change the request as `error.detail` says; do not retry the same call unchanged.

Never print the API key or send it anywhere except Suprsonic.

## Keyless Pay-Per-Call (x402 & Stripe MPP) & Official Ecosystem

- **Keyless x402 / Stripe MPP MCP Server (26 tools, zero signup):** `POST https://suprsonic.ai/api/pay/mcp` (`initialize` and `tools/list` free; unpaid `tools/call` returns HTTP 402 with Base USDC / Tempo USDC.e pricing from $0.01 to $0.09/call).
- **Video Download, STT & Subtitles:** `/v1/video/download` (YouTube, TikTok, Reels, X, Facebook -> MP4/MP3/M4A), `/v1/audio/stt` (batch speech-to-text), and `/v1/audio/subtitle` (timed SRT/VTT captions).
- **Official Ecosystem Integrations:** [Official n8n Verified Node](https://suprsonic.ai/integrations/n8n) | [Official Make.com App](https://suprsonic.ai/integrations/make) | [12 Official Apify Store Actors](https://suprsonic.ai/integrations/apify) | [Plans & $9 Starter Pack](https://suprsonic.ai/plans).
