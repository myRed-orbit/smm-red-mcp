# SMM RED MCP Server

Official documentation and registry metadata for the **SMM RED** remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server.

Connect **Claude**, **ChatGPT**, **Cursor**, **Claude Code**, **Raycast**, **Zed**, **n8n**, or any MCP-compatible AI client directly to SMM RED to browse live SMM services, inspect the Market Stability Index, quote Digital Store items, audit your catalog, track orders, and talk to support.

- **OAuth 2.1 Endpoint (1-click sign-in):** `https://smm.red/mcp/oauth` (PKCE S256 & Dynamic Client Registration)
- **Public & Key Endpoint:** `https://smm.red/mcp` (Streamable HTTP, JSON-RPC 2.0)
- **OAuth Discovery Metadata:** `https://smm.red/.well-known/oauth-authorization-server`
- **Server Card:** `https://smm.red/.well-known/mcp/server-card.json`
- **Docs & Key Manager:** https://smm.red/api?tab=mcp
- **Live Market Stability Index:** https://smm.red/market-index
- **API v2 SDKs:** https://github.com/myRed-orbit/smm-red-api-v2

> This repository hosts public documentation and registry metadata only. No backend source code is published here.

## Features

- **1-click OAuth 2.1 sign-in:** Connect Claude.ai, ChatGPT, Cursor, Claude Code, Raycast, or Zed using `https://smm.red/mcp/oauth` with browser consent, PKCE S256, Dynamic Client Registration (RFC 7591), and rotating refresh tokens.
- **Public read-only access with zero setup:** 11 tools, 4 prompts, and 2 live resources work immediately on `https://smm.red/mcp` without an API key or account.
- **Dedicated personal MCP keys:** Create up to 5 named `smmred_mcp_` keys per account on https://smm.red/api?tab=mcp for scripts and automations like n8n (isolated from REST API v2 tokens).
- **Safe by default:** Both OAuth sessions and manual keys start in read-only mode. Catalog/refill/cancel/support (`OPS`) and balance-spending order creation (`ORDERS`) are controlled by separate toggles.
- **Atomic spend caps & audit log:** Configure per-order and daily USD spend limits, enforce required `idempotency_key` on every order, and review recent actions directly in your dashboard.
- **18 languages:** Pass `Accept-Language` (e.g. `en`, `ru`, `es`, `de`, `tr`, `ar`, `pt-BR`) for localized names, notes, and prompts.

## Quick Start

### OAuth 2.1 (1-click sign-in, recommended)

Use `https://smm.red/mcp/oauth` in any OAuth-capable MCP client:

- **Claude.ai / ChatGPT:** Settings -> Connectors -> Add custom connector -> paste `https://smm.red/mcp/oauth`.
- **Cursor / Raycast / Zed:** Add `https://smm.red/mcp/oauth` as a remote Streamable HTTP MCP server and complete sign-in in your browser.
- **Claude Code CLI:**

```bash
claude mcp add --transport http smm-red https://smm.red/mcp/oauth
```

You will be redirected to SMM RED to pick read-only, `OPS`, or `ORDERS` permissions and optional USD spend caps. You can inspect activity or revoke access anytime at https://smm.red/api?tab=mcp.

### Claude Code CLI (Public or Static Key)

```bash
# Public read-only (no key required)
claude mcp add --transport http smm-red https://smm.red/mcp

# With a personal MCP key
claude mcp add --transport http smm-red https://smm.red/mcp \
  --header "Authorization: Bearer YOUR_MCP_KEY" \
  --header "Accept-Language: en"
```

### Cursor / Windsurf

Add to your MCP config (`~/.cursor/mcp.json` or equivalent):

```json
{
  "mcpServers": {
    "smm-red": {
      "url": "https://smm.red/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_MCP_KEY",
        "Accept-Language": "en"
      }
    }
  }
}
```

### Claude Desktop

```json
{
  "mcpServers": {
    "smm-red": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://smm.red/mcp",
        "--header",
        "Authorization: Bearer YOUR_MCP_KEY",
        "--header",
        "Accept-Language": "en"
      ]
    }
  }
}
```

### n8n (MCP Client Tool)

```json
{
  "endpoint": "https://smm.red/mcp",
  "serverTransport": "httpStreamable",
  "authentication": "headerAuth",
  "headers": {
    "Authorization": "Bearer YOUR_MCP_KEY",
    "Accept-Language": "en"
  }
}
```

### Public Mode (No Key)

```json
{
  "mcpServers": {
    "smm-red": {
      "url": "https://smm.red/mcp",
      "headers": {
        "Accept-Language": "en"
      }
    }
  }
}
```

### cURL Smoke Test

```bash
curl -X POST https://smm.red/mcp \
  -H "Content-Type: application/json" \
  -H "Accept-Language: en" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_market_index","arguments":{}}}'
```

## Available Tools (28)

Write tools stay hidden from `tools/list` until the corresponding toggle is enabled on your key or OAuth session.

### Public (11 tools, no key required)

| Tool | Description |
| --- | --- |
| `get_market_index` | Current SMM Market Stability Index (0 to 100), daily delta, 7-day trend, and platform status |
| `get_service_updates` | Recent publicly approved service updates (price changes, availability, notices) |
| `list_networks` | Active social networks and service categories |
| `search_services` | Search services with `no_delay`, `only_with_stats`, and sorting (`price_asc`, `price_desc`, `speed_desc`) |
| `search_private_catalog` | Search the extended Private Catalog with `no_delay`, `only_with_stats`, and sorting |
| `get_service_details` | Pricing, limits, description, `stats_status`, speed, and start time for one service |
| `estimate_order` | Calculate USD cost for 1 service or up to 25 items (includes reseller discount when authenticated) |
| `find_replacement_service` | Find healthy, verified replacements for paused, disabled, or delayed services |
| `compare_services` | Compare 1 to 50 service IDs side by side (price, speed, delay, limits, highlights) |
| `search_store_catalog` | Browse Digital Store brands and offers (Steam, Telegram Stars/Premium, gift cards, top-ups) |
| `quote_store_order` | Calculate the exact USD price for a Digital Store item (read-only) |

### Account Read-Only (9 tools, MCP key or OAuth)

| Tool | Description |
| --- | --- |
| `get_balance` | Current USD balance, reseller discount, and MCP key mode/limits |
| `get_order_status` | Status, net charge, remains, start count, link, `can_cancel`, and `can_refill` for 1 to 50 orders |
| `list_recent_orders` | Up to 20 recent orders, optionally filtered by status |
| `list_problem_orders` | Partial, Canceled, or stuck active orders with `link`, `can_refill`, and `can_cancel` |
| `search_my_orders` | Search orders by partial link/username, `service_id`, status, and lookback days |
| `list_my_private_services` | List Private Catalog services added to your account with custom names, notes, and status |
| `audit_my_services` | Audit up to 50 services (or saved Private Catalog services) for delays, outages, and price changes |
| `get_my_spend_summary` | Personal spend summary (1 to 30 days): net spend, refunds, top services with `problem_count`, balance runway |
| `get_support_messages` | Read up to 20 recent messages from your support chat |

### Operations: Catalog, Refills, Cancels & Support (6 tools, `ops` toggle)

| Tool | Description |
| --- | --- |
| `add_private_catalog_service` | Add a Private Catalog item to your account and return its `service_id` |
| `update_my_private_service` | Edit your custom name and/or note on an owned Private Catalog service |
| `remove_my_private_service` | Remove a Private Catalog service from your account |
| `refill_order` | Request a refill for 1 order or up to 20 orders in one call |
| `cancel_order` | Request cancellation for 1 order or up to 20 orders in one call |
| `send_support_message` | Send a message to support (max 5 messages per 10 minutes) |

### Order Creation (2 tools, `orders` toggle)

| Tool | Description |
| --- | --- |
| `create_order` | Place an order with required `idempotency_key` and atomic USD spend limits |
| `bulk_create_orders` | Place up to 10 orders in one batch with pre-flight balance and spend-limit checks |

## Prompts & Resources

- **Built-in Prompts (7 total, 4 public):** `pick_best_service`, `private_catalog_search`, `market_health_brief`, `replace_delayed_service`, plus authenticated reseller prompts.
- **Live Resources (2):** `smmred://market-index` and `smmred://networks`.

## Security & Rate Limits

- **OAuth 2.1 security:** Supports RFC 9728 Protected Resource Metadata, RFC 8414 Authorization Server Metadata, RFC 7591 Dynamic Client Registration with strict `redirect_uris` validation, RFC 8707 `resource` binding, mandatory PKCE `S256`, single-use authorization codes (60s TTL), and rotating refresh tokens with reuse detection and instant family revocation.
- **Key isolation:** Dedicated key prefix (`smmred_mcp_`). Tokens are stored hashed (SHA-256) and never work on `/api/v2` (and API v2 tokens never work on `/mcp` or `/mcp/oauth`).
- **Header-only auth:** `Authorization: Bearer <token>` or `X-MCP-Key`. Keys passed in URL query strings are rejected.
- **Instant revocation:** Revoking any OAuth connection or static key at https://smm.red/api?tab=mcp immediately invalidates its access and refresh tokens.
- **Least privilege by default:** Default mode is strictly read-only. Operations (`OPS`) and balance-spending orders (`ORDERS`) are enabled independently per key.
- **Rate limits:** 20 req/min (200/hour) without a key; 120 req/min with a key; 20 write calls/min; 5 support messages per 10 minutes; 10 client registrations/min (60/hour).
- Only public catalog data, market stability status, and your own orders/messages are exposed.

## License

MIT License. See [LICENSE](LICENSE).
