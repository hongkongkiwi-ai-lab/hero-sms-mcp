---
name: hero-sms-mcp
description: Unofficial Rust CLI and MCP server for HeroSMS covering 50 REST and SMS-Activate compatibility operations (SMS activations, rentals, email activations, classifiers, prices, and statistics) with caller-owned credentials. Use when querying HeroSMS services, prices, countries, or managing SMS/email activations and OTPs.
license: MIT
---

# hero-sms-mcp

`hero-sms-mcp` is a Rust CLI and Model Context Protocol (MCP) server for HeroSMS. One shared catalog covers 50 documented operations (25 REST and 25 SMS-Activate compatibility operations) across native CLI, stdio MCP, local Streamable HTTP / legacy SSE, and Cloudflare Workers.

## Install

Build or install the binary from source:

```bash
cargo install --git https://github.com/hongkongkiwi/hero-sms-mcp --locked
# or from a local checkout:
cargo build --locked --release
# binary at ./target/release/hero-sms-mcp
```

## Authentication & Credentials

- **CLI & stdio MCP**: Set `HEROSMS_API_KEY` in the process environment. No `--api-key` CLI flag is accepted.
- **Native HTTP (`serve`) & Cloudflare Worker**: Supply `X-HeroSMS-API-Key: <key>` on every HTTP request. HTTP transports never read `HEROSMS_API_KEY`. (`initialize`, `ping`, and `tools/list` do not require credentials.)

## CLI Usage

```bash
# List all 50 operations (mutating operations are tagged)
hero-sms-mcp list

# Inspect exact JSON input schema for an operation
hero-sms-mcp describe buyActivationBatch

# Call a read-only operation
HEROSMS_API_KEY=... hero-sms-mcp call getCountries
HEROSMS_API_KEY=... hero-sms-mcp call getActivationOtpLast --args '{"activationId":123}'

# Call a mutating operation (requires --yes; spends real account balance)
HEROSMS_API_KEY=... hero-sms-mcp call buyActivationBatch --yes \
  --args '{"body":{"service":"tg","country":2,"amount":1}}'
```

Parameters are flat JSON arguments under `--args`, with JSON request payloads nested under `"body"`. Always run `describe <operation>` first to confirm required fields and whether the call is mutating.

## MCP Server Setup

### Stdio

```json
{
  "mcpServers": {
    "hero-sms": {
      "command": "/path/to/hero-sms-mcp",
      "args": ["stdio"],
      "env": {
        "HEROSMS_API_KEY": "your-herosms-api-key"
      }
    }
  }
}
```

### Native Streamable HTTP & Legacy SSE

```bash
hero-sms-mcp serve --port 3000
```

- Binds only `127.0.0.1:<port>`. Use the exact authority `127.0.0.1:3000` (not a different `Host` alias).
- **Streamable HTTP**: `POST http://127.0.0.1:3000/mcp` with `Content-Type: application/json`, `Accept: application/json, text/event-stream`, `X-HeroSMS-API-Key: <key>`, and `MCP-Protocol-Version` (`2025-03-26` or `2025-06-18`). Stateless (`GET /mcp` returns `405`).
- **Legacy HTTP+SSE (native only)**: `GET /sse` with `X-HeroSMS-API-Key`, then `POST` JSON-RPC to the advertised `/messages?sessionId=...` endpoint (protocol `2024-11-05`, 5-minute session expiry).

### Cloudflare Workers

The `worker/` crate deploys the same Rust core as a stateless `/mcp` Worker (no legacy SSE, no stored Worker secret; callers send `X-HeroSMS-API-Key`). Because a public deployment accepts any caller-supplied HeroSMS key, place Cloudflare Access or rate limiting in front of it before publishing.

Run these commands from a local checkout of the repository root (which contains `worker/` and `wrangler.toml`; `cargo install --git` only installs the native binary):

```bash
git clone https://github.com/hongkongkiwi/hero-sms-mcp
cd hero-sms-mcp
rustup target add wasm32-unknown-unknown
cargo install worker-build --version 0.8.7 --locked
worker-build --release worker
npx wrangler dev     # local development session
npx wrangler deploy  # publish to Cloudflare Workers
```

## Cautions

- **Real money / no dry-run**: Calls go directly to `hero-sms.com`. Mutating operations change account state and may spend real account balance; there is no simulation mode or automatic retry.
- **Explicit confirmation**: CLI mutations require `--yes`. In MCP mode, confirm with the user before invoking any mutating tool.
- **Dropped connections**: If a request or legacy SSE stream drops during a purchase/mutation, check activation history or account state before retrying.
- **Sensitive output**: Responses may contain phone numbers and OTP codes; avoid logging tool outputs or `X-HeroSMS-API-Key` headers.
