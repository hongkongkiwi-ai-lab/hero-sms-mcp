---
name: hero-sms-mcp
description: Interact with HeroSMS via CLI or MCP to inspect balance, countries, services, prices, and manage SMS/email activations and OTPs.
license: MIT
---

# HeroSMS MCP (`hero-sms-mcp`)

Rust CLI, Model Context Protocol (MCP) server (stdio, Streamable HTTP, legacy SSE), and Cloudflare Worker for HeroSMS. One shared catalog covers all 50 documented operations (25 REST and 25 SMS-Activate compatibility operations).

## Installation

```bash
cargo install --git https://github.com/hongkongkiwi/hero-sms-mcp --locked
```

Or build from source:

```bash
git clone https://github.com/hongkongkiwi/hero-sms-mcp
cd hero-sms-mcp
cargo build --locked --release
# Binary: ./target/release/hero-sms-mcp
```

## Configuration & Environment Variables

| Variable / Header | Required | Default | Description |
| --- | --- | --- | --- |
| `HEROSMS_API_KEY` | CLI & stdio MCP | unset | HeroSMS API key passed in the process environment. No `--api-key` CLI flag is accepted. |
| `X-HeroSMS-API-Key` | HTTP & Worker | none | HTTP request header carrying the caller's HeroSMS API key. HTTP transports never read `HEROSMS_API_KEY` from the server environment. |

## CLI Usage

Binary name: `hero-sms-mcp`. Subcommands: `tools`, `list`, `describe`, `call`, `stdio`, `serve`.

```bash
# List all 50 operations (no API key required)
hero-sms-mcp tools
hero-sms-mcp tools --json
hero-sms-mcp list

# Inspect parameter schema and whether an operation is mutating
hero-sms-mcp describe buyActivationBatch

# Read-only operations
HEROSMS_API_KEY=... hero-sms-mcp call getBalance
HEROSMS_API_KEY=... hero-sms-mcp call getCountries
HEROSMS_API_KEY=... hero-sms-mcp call getActivationOtpLast --args '{"activationId":123}'

# Mutating operations require --yes (spends real account balance / changes state)
HEROSMS_API_KEY=... hero-sms-mcp call buyActivationBatch --yes \
  --args '{"body":{"service":"tg","country":2,"amount":1}}'
```

Parameters are flat JSON arguments under `--args`, with JSON request payloads nested under `"body"`.

## MCP Server Usage

### Stdio

```bash
HEROSMS_API_KEY=... hero-sms-mcp stdio
```

Example MCP client config:

```json
{
  "mcpServers": {
    "hero-sms": {
      "command": "hero-sms-mcp",
      "args": ["stdio"],
      "env": {
        "HEROSMS_API_KEY": "<your-herosms-api-key>"
      }
    }
  }
}
```

### Local HTTP (Streamable HTTP + Legacy SSE)

```bash
hero-sms-mcp serve --port 3000
```

Binds only `127.0.0.1:<port>` (use the exact `Host` `127.0.0.1:3000`).
- Streamable HTTP: `POST http://127.0.0.1:3000/mcp` with `Content-Type: application/json`, `Accept: application/json, text/event-stream`, `X-HeroSMS-API-Key: <key>`, and `MCP-Protocol-Version` (`2025-03-26` or `2025-06-18`).
- Legacy HTTP+SSE (native only): `GET /sse` with `X-HeroSMS-API-Key`, then `POST` JSON-RPC to `/messages?sessionId=<id>` (protocol `2024-11-05`, 5-minute session expiry).

Example HTTP client config:

```json
{
  "mcpServers": {
    "hero-sms": {
      "type": "http",
      "url": "http://127.0.0.1:3000/mcp",
      "headers": {
        "X-HeroSMS-API-Key": "<your-herosms-api-key>"
      }
    }
  }
}
```

### Cloudflare Worker

`worker/` deploys the same Rust core as a stateless `/mcp` Worker (no legacy SSE, no stored Worker secret; callers send `X-HeroSMS-API-Key`). Put Cloudflare Access or rate limiting in front of public deployments.

```bash
cd worker
rustup target add wasm32-unknown-unknown
cargo install worker-build --version 0.8.7 --locked
worker-build --release worker
npx wrangler dev       # local dev
npx wrangler deploy    # deploy to Cloudflare Workers
```

## Tools

All 50 operations from `reference/catalog.json` (`*` = mutating, requires `--yes` in CLI and explicit user confirmation in MCP):

- **REST Activations**: `getActivationHistory`, `getActivationOtpLast`, `getActivationOtpList`, `getActiveActivations`, `buyActivationBatch*`, `cancelActivation*`, `finishActivation*`, `replaceActivation*`, `reactivateActivation*`, `reactivateOptions`, `prolongActivation*`, `prolongOptions`, `prolongActivationHistory`, `customDurations`, `getActivationStats`, `getActivationOffers`
- **REST Email Activations**: `getEmailActivations`, `buyEmailActivation*`, `buyEmailActivationBatch*`, `getEmailActivation`, `cancelEmailActivation*`, `reorderEmailActivation*`, `getEmailDomains`, `getEmailOffers`, `getDeliverabilityStats`
- **SMS-Activate Compatibility**: `getBalance`, `getNumber*`, `getNumberV2*`, `setStatus*`, `getStatus`, `getStatusV2`, `saGetActiveActivations`, `getHistory`, `reactivate*`, `saReactivateOptions`, `prolong*`, `saProlongOptions`, `prolongHistory`, `getCountries`, `getServicesList`, `getOperators`, `getPrices`, `getTopCountriesByService`, `getTopCountriesByServiceRank`, `serviceCountRent`, `getRentServicesAndCountries`, `getRentNumber*`, `getAllSms`, `saFinishActivation*`, `saCancelActivation*`

## Cautions

- **Real money / no dry-run**: Calls go directly to `hero-sms.com`. Mutating operations change account state and may spend real account balance.
- **Explicit confirmation**: CLI mutations require `--yes`. In MCP mode, confirm with the user before invoking any mutating tool.
- **Dropped connections**: Check activation history or account state before retrying a purchase or mutation after a dropped request.
- **Sensitive output**: Responses may contain phone numbers and OTP codes; avoid logging tool outputs or `X-HeroSMS-API-Key` headers.
