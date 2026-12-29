# hero-sms-mcp

Rust CLI, Model Context Protocol (MCP) server, and Cloudflare Worker for [HeroSMS](https://hero-sms.com). One shared catalog covers all 50 documented HeroSMS operations (25 REST and 25 SMS-Activate compatibility operations) across native CLI, stdio MCP, local Streamable HTTP / legacy SSE, and Cloudflare Workers.

**Warning:** HeroSMS calls go directly to `hero-sms.com`. Mutating calls can spend real account balance. There is no simulation mode, automatic retry, server-owned key, or upstream URL override.

## Installation

```bash
cargo install --git https://github.com/hongkongkiwi/hero-sms-mcp --locked
```

Or build from a local checkout:

```bash
git clone https://github.com/hongkongkiwi/hero-sms-mcp
cd hero-sms-mcp
cargo build --locked --release
# Binary: ./target/release/hero-sms-mcp
```

## Authentication & Credentials

| Surface | Credential Mechanism | Notes |
| --- | --- | --- |
| CLI & stdio MCP | `HEROSMS_API_KEY` env var | Pass via secret manager or process environment. No `--api-key` CLI flag is accepted. |
| Local HTTP & Cloudflare Worker | `X-HeroSMS-API-Key` HTTP header | Every remote call supplies its own key. HTTP transports never read `HEROSMS_API_KEY`. |

`initialize`, `ping`, `tools`, `list`, and `describe` do not require credentials.

## CLI Usage

```bash
# List all 50 operations (or --json for full schemas)
hero-sms-mcp tools
hero-sms-mcp tools --json
hero-sms-mcp list

# Inspect parameter schema and mutating flag
hero-sms-mcp describe buyActivationBatch

# Read-only calls
HEROSMS_API_KEY=... hero-sms-mcp call getBalance
HEROSMS_API_KEY=... hero-sms-mcp call getCountries
HEROSMS_API_KEY=... hero-sms-mcp call getActivationOtpLast --args '{"activationId":123}'

# Mutating calls require --yes
HEROSMS_API_KEY=... hero-sms-mcp call buyActivationBatch --yes \
  --args '{"body":{"service":"tg","country":2,"amount":1}}'
```

Parameters are flat JSON arguments under `--args`, with JSON request payloads nested under `"body"`. Query names such as `services[]` retain their documented spelling. Arrays serialize as repeated query parameters; `sort` serializes as deep-object keys such as `sort[id]`. Original operation IDs remain aliases, including opaque IDs replaced by meaningful tool names.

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

Stdio reads one JSON-RPC object per line and writes only responses to stdout.

### Local HTTP Transports

```bash
hero-sms-mcp serve --port 3000
```

Native HTTP binds only `127.0.0.1` (use the exact authority `127.0.0.1:3000`, not a different `Host` alias).

- **Modern Streamable HTTP (`/mcp`)**: Stateless `POST /mcp` with `Content-Type: application/json`, `Accept: application/json, text/event-stream`, and `X-HeroSMS-API-Key`. `GET /mcp` returns `405`. Supported protocol versions: `2025-03-26` and `2025-06-18` (send `MCP-Protocol-Version` on subsequent requests).
- **Legacy HTTP+SSE (native only)**: `GET /sse` with `X-HeroSMS-API-Key`, consume the `endpoint` event, then `POST` JSON-RPC to `/messages?sessionId=...` with the same key header. Uses protocol `2024-11-05`. Sessions expire after five minutes, have bounded queues, and are isolated by credential (at most 128 sessions per process).

Security details: HTTP validates same-origin `Origin` headers when present; no browser CORS access is granted. Request bodies are limited to 1 MiB, upstream responses to 4 MiB, upstream timeout to 30 seconds, redirects are rejected, and transport errors omit request URLs and credentials. Output redacts literal key echoes; upstream data can still contain sensitive phone numbers and OTPs.

### Cloudflare Workers

The Worker uses the same Rust core and implements only modern HTTP `/mcp` (no legacy SSE, no stored Worker secret; callers supply `X-HeroSMS-API-Key` on each request):

```bash
rustup target add wasm32-unknown-unknown
cargo install worker-build --version 0.8.7 --locked
worker-build --release worker
npx wrangler dev
npx wrangler deploy
```

Because a public Worker accepts any caller-supplied key, put Cloudflare Access or rate limiting in front of public deployments. Do not put credentials in URLs.

## Tools

All 50 operations from `reference/catalog.json` (`*` = mutating):

- **REST Activations (16)**: `getActivationHistory`, `getActivationOtpLast`, `getActivationOtpList`, `getActiveActivations`, `buyActivationBatch*`, `cancelActivation*`, `finishActivation*`, `replaceActivation*`, `reactivateActivation*`, `reactivateOptions`, `prolongActivation*`, `prolongOptions`, `prolongActivationHistory`, `customDurations`, `getActivationStats`, `getActivationOffers`
- **REST Email Activations (9)**: `getEmailActivations`, `buyEmailActivation*`, `buyEmailActivationBatch*`, `getEmailActivation`, `cancelEmailActivation*`, `reorderEmailActivation*`, `getEmailDomains`, `getEmailOffers`, `getDeliverabilityStats`
- **SMS-Activate Compatibility (25)**: `getBalance`, `getNumber*`, `getNumberV2*`, `setStatus*`, `getStatus`, `getStatusV2`, `saGetActiveActivations`, `getHistory`, `reactivate*`, `saReactivateOptions`, `prolong*`, `saProlongOptions`, `prolongHistory`, `getCountries`, `getServicesList`, `getOperators`, `getPrices`, `getTopCountriesByService`, `getTopCountriesByServiceRank`, `serviceCountRent`, `getRentServicesAndCountries`, `getRentNumber*`, `getAllSms`, `saFinishActivation*`, `saCancelActivation*`

## Contract Provenance and License

`reference/catalog.json` contains extracted endpoint, parameter, and validation facts (not an upstream implementation). It was generated from `docs/openapi.json` in [`yikedu7/hero-sms-skill`](https://github.com/yikedu7/hero-sms-skill) at commit `63f2c2c9923eda422cd518ae3c78d98b4dd3d005`. To refresh facts from a local reference copy:

```bash
python3 scripts/extract_catalog.py /absolute/path/to/reference/openapi.json reference/catalog.json
```

See [LICENSE](./LICENSE) (MIT).

## Verification

```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test --locked
cargo check --locked -p hero-sms-mcp-worker --target wasm32-unknown-unknown
```
