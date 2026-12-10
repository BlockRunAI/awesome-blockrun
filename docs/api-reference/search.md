---
title: Search API
description: Real-time search across web and news via Grok Live Search — one flat price per call in USDC over x402, no API key.
---

# Search API

Real-time search across web and news using Grok AI.

:::tip{title="Have an API key?"}
Call the same path on `https://api.blockrun.ai/v1/…` with `Authorization: Bearer brk_live_...`. No wallet, no signature, and no $0.001 fee. See [Enterprise API](../getting-started/enterprise-api.md#services).
:::

## Endpoint

```
POST https://blockrun.ai/api/v1/search
```

## Request

### Headers

| Header | Required | Description |
|--------|----------|-------------|
| `Content-Type` | Yes | Must be `application/json` |
| `PAYMENT-SIGNATURE` | Conditional | Base64-encoded x402 payment payload (required after 402, x402 v2). `X-PAYMENT` is accepted as an alias. |
| `Prefer` | No | Send `respond-async` to get `202` with `poll_url` after about ten seconds instead of holding the connection. See [result recovery](agent-wallet-integration.md). |

### Body Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `query` | string | Yes | Search query text (1-1000 characters) |
| `sources` | array | No | Any of `"web"`, `"news"` (default: `["web"]`); anything else is a `400` before payment |
| `max_results` | integer | No | Maximum results per source, 1-50 (default: 10) |
| `from_date` | string | No | Start date filter (`YYYY-MM-DD`) |
| `to_date` | string | No | End date filter (`YYYY-MM-DD`) |

### Source Types

| Source | Description |
|--------|-------------|
| `web` | General web search results |
| `news` | News articles from major outlets |

## Response

### Success (200)

```json
{
  "query": "latest AI funding rounds",
  "summary": "Several major AI companies have announced significant funding rounds...",
  "citations": [
    { "url": "https://techcrunch.com/ai-startup-series-b", "title": "techcrunch.com" },
    { "url": "https://www.reuters.com/technology/ai-funding-round", "title": "reuters.com" }
  ],
  "sources_used": 10,
  "model": "xai/grok-3-mini"
}
```

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `query` | string | The original search query |
| `summary` | string | AI-generated summary of search results with citations |
| `citations` | object[] | Sources cited by the summary, in citation order, deduplicated. Each is `{ "url": string, "title": string }`; `title` is the source's hostname (e.g. `reuters.com`). |
| `sources_used` | integer | Number of sources actually queried (falls back to `max_results` when upstream does not report it) |
| `model` | string | Model used for search (currently `xai/grok-3-mini`) |

Successful responses also carry two headers: `PAYMENT-RESPONSE` (the x402 v2 settlement receipt — base64 JSON with `success`, `transaction`, `network`, `payer`) and `X-Payment-Receipt` (the on-chain settlement transaction hash).

### Recovering an existing submission (409 or 202)

Retry the original signed credential to obtain its existing `poll_url` without another charge. Without `Prefer: respond-async`, this returns `409` with `code: "SEARCH_ALREADY_SUBMITTED"`; callers that opt into async receive `202`. The pointer contains no private result. Poll it with a fresh proof from the submitting wallet as described in [result recovery](agent-wallet-integration.md). Saving the result runs after the paid answer is ready, so a slow final storage write does not hold the original response open.

### Payment Required (402)

When you first make a request without payment, you'll receive:

```json
{
  "x402Version": 2,
  "accepts": [{
    "scheme": "exact",
    "network": "eip155:8453",
    "amount": "81000",
    "asset": "0x8335…",
    "payTo": "0x…",
    "maxTimeoutSeconds": 300
  }],
  "error": "Payment Required",
  "message": "This endpoint requires x402 payment",
  "price": {
    "amount": "0.0810",
    "currency": "USD",
    "perCallPrice": 0.08,
    "maxResults": 10
  },
  "paymentInfo": {
    "network": "base",
    "asset": "USDC",
    "x402Version": 2
  }
}
```

The full x402 v2 payment requirements are in the `X-Payment-Required` and `PAYMENT-REQUIRED` headers (base64 JSON, identical content) and in `WWW-Authenticate: X402 requirements="..."`, and are now also mirrored at the top of the JSON body as `x402Version`/`accepts` (for clients that only read the body). Sign against `accepts[0].amount` (header or body, they're identical): it is the exact USDC (6-decimal) amount you will be charged — `81000`, i.e. $0.081, for every search. `price.amount` in the body is the same figure rounded to 4 decimals for display (`"0.0810"`), and `price.perCallPrice` is the $0.08 before the fee. Payment authorizations are valid for `maxTimeoutSeconds: 300`.

A `GET` to the same URL returns a 402 quoting the flat per-call price — useful for discovery.

### Payment verification failed (402)

If a payment header is present but does not verify, the body carries a machine-readable `code` so a client can branch on it instead of parsing `details`:

```json
{
  "error": "Payment verification failed",
  "code": "PAYMENT_UNFUNDED",
  "message": "The payment authorization could not be executed on-chain. ...",
  "details": "<raw verifier error>"
}
```

| `code` | Meaning |
|--------|---------|
| `PAYMENT_INVALID` | Signature, amount, network or recipient did not match the requirements (default when nothing more specific applies; `message` is omitted) |
| `PAYMENT_UNFUNDED` | The authorization could not execute on-chain — usually insufficient USDC on Base, or an expired `validAfter`/`validBefore` window |
| `PAYMENT_BLOCKHASH_STALE` | Solana-gateway only: signed against an expired blockhash — re-sign against a current one |
| `PAYMENT_REPLAY` | The same authorization was already used (`error: "Payment authorization already used"`). Sign a fresh authorization for every request |

A `402` with `error: "Payment settlement failed"` means the search ran but settlement did not complete; nothing was charged.

## Pricing

Search is **$0.08 per call**, plus the flat $0.001 per-transaction fee charged on every paid call — **$0.081 in total**, whatever `max_results` is.

It is one price because the work behind a search does not scale with `max_results`: each call runs as many searches as the query needs and reads the pages it finds, and that is what it costs. A per-result price would overcharge the default request and undercharge a small one.

(Before 2026-09-29 this endpoint charged `max_results × $0.025 × 1.05 + $0.001` — $0.2635 at the default 10.)

## Examples

::::tabs

:::tab{label="cURL"}
```bash
# Step 1: Get price (will return 402)
curl -X POST https://blockrun.ai/api/v1/search \
  -H "Content-Type: application/json" \
  -d '{
    "query": "latest AI funding rounds",
    "sources": ["web", "news"],
    "max_results": 10
  }'

# Step 2: Sign payment and retry (SDK handles this automatically)
curl -X POST https://blockrun.ai/api/v1/search \
  -H "Content-Type: application/json" \
  -H "PAYMENT-SIGNATURE: <base64-encoded-payment>" \
  -d '{
    "query": "latest AI funding rounds",
    "sources": ["web", "news"],
    "max_results": 10
  }'
```
:::

:::tab{label="Python"}
```python
from blockrun_llm import LLMClient

client = LLMClient()

# Basic search
results = client.search("latest AI funding rounds")
print(results.summary)

# Advanced search with date filtering
results = client.search(
    "OpenAI announcements",
    sources=["web", "news"],
    max_results=25,
    from_date="2026-01-01",
    to_date="2026-02-24"
)
print(results.summary)
for cite in results.citations or []:
    print(f"  - {cite['title']}: {cite['url']}")
```
:::

:::tab{label="TypeScript"}
```typescript
import { LLMClient } from '@blockrun/llm';

const client = new LLMClient({ privateKey: '0x...' });

// Basic search
const results = await client.search('latest AI funding rounds');
console.log(results.summary);

// Advanced search with date filtering
const filtered = await client.search('OpenAI announcements', {
  sources: ['web', 'news'],
  maxResults: 25,
  fromDate: '2026-01-01',
  toDate: '2026-02-24'
});
console.log(filtered.summary);
filtered.citations?.forEach(cite =>
  console.log(`  - ${cite.title}: ${cite.url}`)
);
```
:::

::::

## Chat Completions Alternative

You can also access Grok's live search through the Chat Completions API by including `search_parameters` in a request to an `xai/` (Grok) model — other models do not search, and the SDKs refuse search on them:

```json
{
  "model": "xai/grok-4.3",
  "messages": [{"role": "user", "content": "What's trending in AI today?"}],
  "search_parameters": {
    "mode": "on",
    "sources": [{"type": "web"}, {"type": "news"}],
    "max_search_results": 10,
    "return_citations": true
  }
}
```

This gives you the raw chat completion response with search-augmented context. The `/v1/search` endpoint provides a more structured search-specific response format.

## Error Codes

| Code | Description |
|------|-------------|
| 400 | Invalid request — body is not JSON (`code: "INVALID_JSON"`) or fails validation (`error: "Invalid request body"` with Zod `details`) |
| 402 | Payment required, payment verification failed (see `code` above), replayed authorization (`PAYMENT_REPLAY`), or settlement failed (`payment_status: "not_charged"`) |
| 409 | `code: "SEARCH_ALREADY_SUBMITTED"` — this signed credential was already submitted; the body carries its `poll_url` (see [recovering an existing submission](#recovering-an-existing-submission-409-or-202)) |
| 500 | `error: "Search failed"` with `payment_status` (`not_charged`, or `unknown` — check the original receipt before signing again), or `error: "Internal server error"` |

Upstream calls are made only after payment verifies; settlement happens after the search returns, so a failed search is never charged.

### Error Response

```json
{
  "error": "Invalid request body",
  "details": [
    {
      "code": "too_small",
      "minimum": 1,
      "path": ["query"],
      "message": "String must contain at least 1 character(s)"
    }
  ]
}
```

## What's next?

::::cards

:::card{title="Chat Completions" href="chat-completions.md" icon="Brain"}
Add `search_parameters` to a Grok (`xai/`) chat call for search-augmented context.
:::

:::card{title="Intelligence Pricing" href="../products/intelligence/pricing.md" icon="TrendingUp"}
Per-token model pricing alongside the per-call search price.
:::

:::card{title="Error Handling" href="errors.md" icon="Code"}
The gateway-wide error envelope and 402 / 429 handling.
:::

::::
