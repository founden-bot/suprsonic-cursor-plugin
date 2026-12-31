---
name: suprsonic
description: Use Suprsonic's OAuth 2.1 remote MCP tools for live web research and anti-bot Markdown scraping, voice/TTS and speaker-diarized transcription, studio image generation and background removal, and real-time email finding and MX/SMTP verification on one pay-per-use balance.
---

# Suprsonic tools in Grok Bot and Cursor

This plugin connects directly to Suprsonic's hosted OAuth 2.1 remote MCP server (`https://suprsonic.ai/v1/mcp`).
No API key copy-paste is needed: on the first tool call, your client opens Suprsonic's sign-in and Allow screen and stores the connection automatically.

Every tool states its credit cost in its description. Failed calls cost 0 credits. New accounts start with 25 free credits on email confirmation, and `check_balance` (free, 0 credits) returns your live balance plus direct 1-click credit-pack refill links ($9 for 500 credits, valid 12 months, no subscription) so you never have to leave chat.

## Core vertical workflows

### 1. Live web research and scraping
- `search`: Live Google web, News, Scholar, Shopping, and Maps search (`mode: "serp"` for organic results, `mode: "ai"` for cited synthesis, `vertical: "maps"` / `"reviews"` for local places).
- `scrape`: Scrape any URL (including JavaScript and anti-bot pages) into clean LLM-ready Markdown (`mode: "fast"`, `"standard"`, or `"thorough"`).
- `research`: Multi-step live web research combining search, scraping, entity enrichment, and a cited synthesis report.
- `screenshot`: Capture viewport or full-page rendered webpage screenshots.
- `site-intel` / `documents`: Inspect WHOIS, DNS, SSL, and tech stack, or extract structured JSON from URLs and documents.

### 2. Voice, TTS, and transcription
- `tts`: Generate lifelike spoken voiceovers and narration (MP3 or raw `linear16` PCM).
- `transcribe`: Transcribe audio, video files, or video links with speaker diarization and timestamps.
- `subtitle`: Generate timed SRT/VTT subtitle files.
- `sound-generate`: Generate sound effects and short audio clips from text prompts.

### 3. Image generation and editing
- `images`: Generate studio-quality marketing visuals, hero art, product visuals, and illustrations from text prompts.
- `bg-remove`: Cut out transparent PNG backgrounds from any image.

### 4. Email verification and B2B enrichment
- `email-verify`: Real-time MX/SMTP deliverability, disposable, and catch-all verification before outreach.
- `emails`: Find verified work emails from a person's name and company domain.
- `companies`: Enrich company domains with firmographics, headcount, HQ, LinkedIn, and brand metadata.
- `phone-verify`: Validate international phone numbers, line types, and carriers.

### Balance, cost estimates, and 1-click refills
- `check_balance` (free, 0 credits): Check remaining credits, optional `need_credits` shortfall, and get a signed 1-click Stripe Checkout refill link directly in chat.
- `estimate-cost` (free, 0 credits): Price a single tool or multi-step batch workflow before running it.
- If a call returns HTTP 402 (insufficient credits), share the signed 1-click refill link from the response with the user and retry in the same chat once paid (nothing needs reconnecting).
