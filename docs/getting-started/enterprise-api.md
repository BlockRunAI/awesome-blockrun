---
title: Enterprise API
description: One API key for every BlockRun model and service — chat, images, phone calls, voice and data — with balance and usage endpoints.
---

# Enterprise API

The Enterprise API is the same gateway as the x402 API, reached with an **API key instead of a wallet**. You sign in at [user.blockrun.ai](https://user.blockrun.ai), mint a key, fund the account (prepaid credit or a monthly invoice), and every call is metered against that account.

Chat completions, images, video, music, speech, search, prediction markets, RPC, phone numbers and AI calls all work with the key: see [Services](#services). Responses do not show what a call cost. Use `GET /v1/credits` for your balance and `GET /v1/usage` for charges.

**Reference video and audio** (`reference_videos` / `reference_audios` on `POST /v1/videos/generations`, the Seedance 2.0 family and Seedance 2.5) are on here. Each clip adds a charge for every second of reference. Send `duration_seconds` on a clip to be quoted its real length, or leave it out and be quoted the most the model takes (15.2 seconds on the 2.0 family, 30.2 on 2.5). Reference URLs must be `http(s)`, `role` must be `"reference"`, and a model that cannot use them answers `400`.

:::tip{title="Base URL"}
```
https://api.blockrun.ai/v1
```
Not `blockrun.ai` (that host is x402-only) and not `user.blockrun.ai` (that host is the dashboard — `/v1/*` there returns a `wrong_host` error pointing you back here).
:::

## Authentication

Every request carries the key as a Bearer token. Keys are minted in the dashboard under **Keys** and start with `brk_live_`; the first 14 characters are the key's display prefix, which is how the dashboard and `/v1/usage/summary` refer to it.

```bash
curl https://api.blockrun.ai/v1/chat/completions \
  -H "Authorization: Bearer brk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"model": "openai/gpt-5.5", "messages": [{"role": "user", "content": "hello"}]}'
```

Any OpenAI-compatible SDK works by pointing its base URL at `https://api.blockrun.ai/v1` and its API key at your `brk_live_` key:

```python
from openai import OpenAI

client = OpenAI(base_url="https://api.blockrun.ai/v1", api_key="brk_live_...")
client.chat.completions.create(model="openai/gpt-5.5", messages=[{"role": "user", "content": "hello"}])
```

A missing or unknown key returns `401`:

```json
{"error": {"message": "Invalid API key", "type": "authentication_error", "code": "invalid_api_key"}}
```

## Account endpoints

These `GET` endpoints answer questions about the key you are holding. They are **free**, never counted against your rate limit as paid traffic, and **never cached** — the balance you read is the balance the next call is gated on.

| Endpoint | Answers |
|----------|---------|
| `GET /v1/credits` | How much is left, and whether the next call will be refused |
| `GET /v1/account` | Same payload as `/v1/credits` |
| `GET /v1/usage/summary` | Totals over a window, broken down by day, model, endpoint and key |
| `GET /v1/usage` | The row-level ledger, newest first, paginated |
| `GET /v1/usage.csv` | The same rows as a spreadsheet file, whole window, one download |
| `GET /v1/key`, `/v1/activity`, `/v1/generation` | The same ledger in OpenRouter's shapes — see [OpenRouter-compatible billing reads](#openrouter-compatible-billing-reads) |

### `GET /v1/credits` — balance

```bash
curl https://api.blockrun.ai/v1/credits -H "Authorization: Bearer brk_live_..."
```

```json
{
  "object": "credit_balance",
  "account_id": "u-3f9c…",
  "billing_mode": "prepaid",
  "currency": "USD",
  "granted_usd": 500,
  "spent_usd": 137.42,
  "remaining_usd": 362.58,
  "blocked": false,
  "blocked_reason": null,
  "data": { "total_credits": 500, "total_usage": 137.42 }
}
```

| Field | Meaning |
|-------|---------|
| `billing_mode` | `prepaid` — bounded by credit you have paid for. `postpaid` — invoiced monthly, bounded by an agreed credit limit. `ungated` — no ceiling. |
| `granted_usd` | Credit granted to the account, lifetime. |
| `spent_usd` | Spend settled against it, lifetime. |
| `remaining_usd` | What the gate will still allow. **`null` means no ceiling** (an `ungated` account, or a `postpaid` account with no limit set). Render `null` as "unlimited", never as zero. An unfunded `prepaid` account returns `0`, with `blocked: true`. |
| `blocked` | What the gateway would do with your **next** paid call. Read this rather than comparing the numbers yourself — it also covers suspension and the daily cap, which the numbers do not show. |
| `blocked_reason` | Set when `blocked` is `true`: one of the codes in [Refusals](#refusals) below. |

`/v1/account` returns exactly the same object; use whichever name reads better in your code.

`data` is OpenRouter's `GET /credits` body, so code written against it reads ours unchanged. `total_credits - total_usage` equals `remaining_usd`; on an account with no ceiling `total_credits` is `null`, for the same reason `remaining_usd` is.

:::info{title="Balance is the only limit on paid calls"}
Paying accounts carry **no practical requests-per-minute quota** on this gateway — the balance is the bound (see [Rate limits](#rate-limits)). That is why this endpoint exists: a client that cannot read its balance meets the limit as a surprise `402`. Poll it before a batch, and show `remaining_usd` in your CLI.
:::

### `GET /v1/usage/summary` — totals over a window

```bash
curl "https://api.blockrun.ai/v1/usage/summary?window=7d" -H "Authorization: Bearer brk_live_..."
```

| Query | Values | Default |
|-------|--------|---------|
| `window` | `today`, `24h`, `7d`, `30d` | `30d` |
| `from`, `to` | ISO 8601 date or date-time (UTC). Override `window`; `to` is exclusive and never in the future; at most 400 days apart. | — |

```json
{
  "object": "usage_summary",
  "window": {
    "from": "2026-09-07T00:00:00.000Z",
    "to": "2026-09-13T18:22:05.000Z",
    "preset": "7d",
    "timezone": "UTC",
    "day_aligned": false
  },
  "totals": { "usd": 41.17, "calls": 1284, "tokens": 9412330, "unpriced_calls": 0 },
  "per_day": [{ "date": "2026-09-07", "usd": 5.91, "calls": 190 }],
  "per_model": [{ "model": "openai/gpt-5.5", "calls": 900, "usd": 30.02, "input_tokens": 7100000, "output_tokens": 640000 }],
  "per_endpoint": [{ "path": "/v1/chat/completions", "calls": 1200, "usd": 39.10, "unpriced": 0 }],
  "per_key": [{ "key_prefix": "brk_live_Ab3xQ", "calls": 1284, "usd": 41.17, "unpriced": 0 }],
  "last_call_at": "2026-09-13T18:20:41.118Z",
  "unavailable_days": [],
  "counted_through": null
}
```

`today`, `7d` and `30d` start at 00:00 UTC (a 7-day window is today plus the six previous days); `24h` is a rolling day. `calls` counts a media job — a video, an async image, a track — **once**, at its create, however many times it was polled; its charge is in `usd` all the same. `unpriced_calls` counts calls whose charge is still pending. `unavailable_days` names any day that could not be read; it is never silently counted as zero. A query that fails returns `503`.

### `GET /v1/usage` — the ledger

```bash
curl "https://api.blockrun.ai/v1/usage?window=24h&limit=100" -H "Authorization: Bearer brk_live_..."
```

| Query | Values | Default |
|-------|--------|---------|
| `window` | same presets as `/v1/usage/summary` | last 30 days |
| `from`, `to` | ISO 8601 date or timestamp; override `window`. With no zone it is UTC. `from` is inclusive. A timestamp `to` is exclusive; a date-only `to` includes that whole UTC day. A date that does not exist, or a `to` before `from`, returns `400`. | — |
| `limit` | 1 – 500 | 50 |
| `cursor` | the `next_cursor` from the previous page | — |

```json
{
  "object": "list",
  "data": [
    {
      "request_id": "6664f0c1-362f-48a5-9da8-e0e6b36c30d3",
      "timestamp": "2026-09-13T18:20:41.118Z",
      "endpoint": "/v1/chat/completions",
      "model": "openai/gpt-5.5",
      "job_id": null,
      "job_status": null,
      "kind": "chat",
      "input_tokens": 812,
      "output_tokens": 240,
      "cache_creation_tokens": 0,
      "cache_read_tokens": 0,
      "usage_unit": null,
      "usage_units": null,
      "cost_usd": 0.0041,
      "cost_state": "priced",
      "service_tier": "flex",
      "reasoning_effort": "high",
      "status": 200
    }
  ],
  "next_cursor": "MjAyNi0wOS0xM1Qx…",
  "unavailable_days": []
}
```

Rows are newest first. Page with `cursor` until `next_cursor` is `null`; treat the cursor as opaque.

| Field | Meaning |
|-------|---------|
| `kind` | `chat` — a token-priced call you can re-derive from `input_tokens`/`output_tokens` and the [published rate](../products/intelligence/pricing.md) as adjusted by [what a call costs](#what-a-call-costs). `service` — a per-call or per-unit price (search, media, RPC) that only the gateway holds. |
| `cost_state` | `priced` — final. `free` — nothing to charge (a catalogue read, a free model). `pending` — usage recorded, charge not yet settled; it will change, do not treat it as $0. |
| `service_tier` | Processing tier reported by the upstream, when available. |
| `billing_service_tier` | Set to `fast` in the JSON ledger when Fast rates apply. |
| `reasoning_effort` | The reasoning effort the request asked for, exactly as sent. It is not a separate charge. Absent when the request named none. |
| `job_id`, `job_status` | Media only. A `202` create and every later poll of the same job share one `job_id`; the charge lands on the poll that completed. Fold rows by `job_id` to get one line per generation. The job is **one call**, made by its create: each poll is a row — poll as often as you like — but not a call. Sum `cost_usd` over every row; count calls skipping the polls. |
| `usage_unit`, `usage_units` | For non-token charges: what was billed (`image`, `second`, `character` …) and how many. `null` on token-priced rows. |
| `billing_basis`, `image_input_tokens` | `token` on an OpenAI image row (`openai/gpt-image-2`, `gpt-image-2.5-*`, `gpt-image-2.6-*`): a `service` by path, but one you can rebuild — `input_tokens`/`output_tokens` at OpenAI's published per-million rates, `image_input_tokens` being the slice of input at the image-input rate. Absent on every other row. See [Images from OpenAI are billed by token](#images-from-openai-are-billed-by-token). |
| `correction_of` | `null` on a normal row. When set, this row corrects the row whose `request_id` it names: its token and cost fields are signed **deltas** against that row, and it is not a call. Sum `cost_usd` including these; count calls excluding them. |

Pass the `request_id` from a row (also returned on every response as the `x-blockrun-request-id` header) when you contact support about a charge.

### `GET /v1/usage.csv` — the same rows, as a file

```bash
curl -OJ "https://api.blockrun.ai/v1/usage.csv?window=30d" -H "Authorization: Bearer brk_live_..."
```

The rows `GET /v1/usage` returns, for the **whole window** in one download: no paging. It takes the same `window` or `from`/`to`, is free, and opens in Excel without an import step. If any day in the window cannot be read, the download fails rather than arriving short.

Before you sum `cost_usd`: a row whose `cost_state` is `pending` will still change, and a row with `correction_of` set is a change to another row, so add it to cost but do not count it as a call.

## OpenRouter-compatible billing reads

If your tooling already reads OpenRouter's billing API, point it at `https://api.blockrun.ai/v1` with your BlockRun key. These answer from the same ledger as `/v1/usage`, in OpenRouter's field names and types, and are free and never cached. Any of your account's keys can call them — no separate management key.

| Endpoint | OpenRouter equivalent | Notes |
|----------|----------------------|-------|
| `GET /v1/credits` | `GET /credits` | `data.total_credits`, `data.total_usage` — see above. |
| `GET /v1/key` (alias `/v1/auth/key`) | `GET /key` | `usage`, `usage_daily`, `usage_weekly`, `usage_monthly` report the key's spend over its recorded lifetime, the UTC day, week, and month. `limit` / `limit_remaining` report the **account's** limits. `budgets` includes an optional cumulative limit with scope `api_key`. Its `spend_usd` starts at activation, and its `remaining_usd` accounts for in-flight reservations. `effective_budget` is the budget with least headroom. `byok_*` are always 0. |
| `GET /v1/activity` | `GET /activity` | One row per UTC day, model and endpoint for the last 30 **completed** UTC days (today is excluded). Filters: `date=YYYY-MM-DD`, `api_key_hash=<sha256 hex of one of your keys>`. `user_id`, `workspace_id` and `group_by` are refused with 400 — accounts here have no members or workspaces. `endpoint_id` is the endpoint family (`chat/completions`, `videos/generations`), `provider_name` is `BlockRun`, `reasoning_tokens` is 0 (reasoning is inside `completion_tokens`, where it is billed). |
| `GET /v1/generation?id=` | `GET /generation` | `id` is the response body's `id` or the `x-blockrun-request-id` header. Looks back 2 UTC days, at most 20,000 calls; a call is readable a few seconds after it completes, so retry a 404 briefly (OpenRouter behaves the same). At most 60 lookups per minute per account. For anything older use `/v1/usage?from=&to=`. An async call — a media job or a background Response — is answered whole: its create and every poll, with `total_cost` the sum (the charge lands on the poll that settled it) and `job_id` / `job_status` / `rows` saying what was added up. Corrections to a call are folded in, whichever of its ids you ask with. `cost_state: "pending"` means the charge is not final yet (a job still queued or running, a charge not yet priced, or `complete: false` because a day of the lookup could not be read or the scan stopped before the call's first row), so do not book `total_cost: 0` as free. Fields we do not record (latency, finish reason, app attribution) are `null`. |

`/v1/key` and `/v1/activity` also carry `unavailable_days` and `counted_through` beside `data`, as `/v1/usage/summary` does: a day we could not read is named, never counted as zero.

## Services

Everything below runs on the same key and the same balance. The dashboard's
[Tools page](https://user.blockrun.ai/dashboard/tools) shows the same list.
[Images](https://blockrun.ai/docs/api-reference/image-generation),
[live search](https://blockrun.ai/docs/api-reference/search) and
[Decisions](https://blockrun.ai/docs/api-reference/decisions) work too.

### All services

| Service | What it does | Price | Guide |
|---|---|---|---|
| **Phone numbers** | Buy a phone number to call from, and look up who runs any number. | $5.00 a number for 30 days; lookups from $0.01 | [Guide](https://blockrun.ai/docs/api-reference/voice-phone) |
| **Voice calls** | An AI agent phones someone and follows your instructions. Buy a number first. | from $0.54 | [Guide](https://blockrun.ai/docs/api-reference/voice-phone) |
| **Exa web search** | Search the web by meaning, read pages, and get answers with sources. | from $0.002 | [Guide](https://blockrun.ai/docs/api-reference/exa-search) |
| **Prediction markets** | Markets, prices, trades and wallets on Polymarket, Kalshi and others. | from $0.0075 | [Guide](https://blockrun.ai/docs/api-reference/prediction-markets) |
| **DefiLlama** | DeFi protocols, chains, yields and token prices. | from $0.001 | [Guide](https://blockrun.ai/docs/api-reference/defillama) |
| **Market prices** | Crypto, currency, commodity and US stock prices. | Free; US stock prices $0.005 | [Guide](https://blockrun.ai/docs/api-reference/market-data) |
| **Blockchain RPC** | Read and send on Ethereum, Base, Solana and many other chains. | from $0.0005 | [Guide](https://blockrun.ai/docs/api-reference/multi-chain-rpc) |
| **Modal sandboxes** | Run Python code in a private sandbox, with a GPU if you ask for one. | from $0.01 a sandbox | [Guide](https://blockrun.ai/docs/api-reference/modal-sandbox) |
| **0x swaps** | Token swap prices and quotes. | Free | [Guide](https://blockrun.ai/docs/api-reference/zerox-swap) |
| **Music, speech and sound** | Make music, read text aloud, and create sound effects. | from $0.0125 | [Guide](https://blockrun.ai/docs/api-reference/text-to-speech) |
| **Video** | Make a video from text or an image. | from $0.337063 | [Guide](https://blockrun.ai/docs/api-reference/video-generation) |

### Phone numbers and AI calls

Buy a number, then have an AI agent call someone from it. The number belongs to
your account: any of its keys can use it.

1. **Buy a number.** $5.00 for 30 days. US by default.

   ```bash
   curl https://api.blockrun.ai/v1/phone/numbers/buy \
     -H "Authorization: Bearer brk_live_..." -H "Content-Type: application/json" \
     -d '{"country": "US"}'
   ```

2. **Make a call.** $0.54 for a call of up to 30 minutes. `task` says what the
   agent should do. `max_duration` is in minutes and defaults to 5.

   ```bash
   curl https://api.blockrun.ai/v1/voice/call \
     -H "Authorization: Bearer brk_live_..." -H "Content-Type: application/json" \
     -d '{"to": "+14155550100", "task": "Confirm the 3pm appointment, then say goodbye.", "max_duration": 3}'
   ```

3. **Read the result.** Free. `GET /v1/voice/call/{call_id}` gives the status,
   the transcript and the recording. Use `call_id` from step 2.

Send `from` only when the account owns more than one number. Renew a number
before its 30 days end (`POST /v1/phone/numbers/renew`), or it is lost. Calls to
emergency numbers are refused. Text messages are not supported.

[Phone and voice guide](https://blockrun.ai/docs/api-reference/voice-phone)
lists every field and status. Its prices are for wallet payments, which add
$0.001; with a key you pay the prices on this page. Where it says your wallet
owns a number, read your account.

### Voice sessions (GPT Live)

Talk to OpenAI's GPT Live in real time over one WebSocket. **Voice sessions are
turned on per account: ask support.** Other accounts get `403 feature_not_enabled`.

| | |
|---|---|
| Address | `wss://live.blockrun.ai/v1/live/sessions` |
| Auth | `Authorization: Bearer brk_live_...` |
| Models | `gpt-live-1.1`, `gpt-live-1` |
| Price | $0.05 a minute, counted by the second, plus your account's margin |
| Longest session | 30 minutes, or as long as your balance covers |

The events are OpenAI's own, so their [GPT Live guide](https://developers.openai.com/api/docs/guides/live)
applies. With OpenAI's JavaScript SDK, change one line:

```js
import OpenAI from "openai";
import { LiveWS } from "openai/resources/live/ws";

const ws = new LiveWS(new OpenAI({
  apiKey: process.env.BLOCKRUN_API_KEY,
  baseURL: "https://live.blockrun.ai/v1",
}));

ws.socket.on("open", () => ws.send({
  type: "session.start",
  session: {
    model: "gpt-live-1.1",
    instructions: "Be brief and friendly.",
    audio: { format: { type: "audio/pcm", rate: 24000 }, output: { voice: "marin" } },
  },
}));

ws.on("event", (event) => {
  if (event.type === "session.started") startMicrophone();              // yours
  if (event.type === "session.output_audio.delta") play(event.delta);   // yours
  if (event.type === "session.closed") console.log("seconds:", event.usage.seconds);
});
```

Five things to know:

- **Keep sending sound**, silence included, as `session.input_audio.append`.
  After about a minute with none, the session ends with `input_audio_timeout`.
- **Close it yourself** with `session.close`, then wait for `session.closed`.
- **We hold up to 30 minutes of credit** when a session starts ($1.50 at list
  price), and give back what you do not use. With less credit you get a shorter
  session. With less than a minute's worth you get `402`.
- **Your app runs its own tools and thinking** (OpenAI calls this client
  delegation), on `/v1/responses` or `/v1/chat/completions` with the same key.
  Responses delegation, stored sessions and custom voices are refused.
- **Keep the key on your server.** A browser or phone app should connect to
  your server, and your server to us.

The charge is OpenAI's own count of seconds. If that count does not arrive, or
is zero for a session that ran, we charge by our own clock.

| Error | Meaning |
|---|---|
| `feature_not_enabled` | Voice sessions are not on for this account |
| `unsupported_delegation`, `unsupported_store`, `unsupported_voice`, `unsupported_field`, `unsupported_event` | Something in the request is not offered here |
| `input_audio_timeout` | No sound arrived for about a minute |
| `too_much_input` | Sound arrived far faster than it can be spoken |
| `session_limit_reached` | 30 minutes, or the most your balance covers |
| `live_unavailable`, `live_connection_lost` | A fault at our end or OpenAI's; start a new session |

### Every service endpoint

#### Phone numbers

Buy a phone number to call from, and look up who runs any number. Billed: per call, or per number for 30 days.

| Endpoint | Body fields | Price |
|---|---|---|
| `POST /v1/phone/lookup` | `phoneNumber` (required) | $0.01 per call |
| `POST /v1/phone/lookup/fraud` | `phoneNumber` (required) | $0.05 per call |
| `POST /v1/phone/numbers/buy` | `country`, `areaCode` | $5.00 per call. One number for 30 days |
| `POST /v1/phone/numbers/renew` | `phoneNumber` (required) | $5.00 per call. 30 more days. A number not renewed is lost when its term ends |
| `POST /v1/phone/numbers/list` | — | $0.001 per call |
| `POST /v1/phone/numbers/release` | `phoneNumber` (required) | Free |

#### Voice calls

An AI agent phones someone and follows your instructions. Buy a number first. Billed: per phone call.

| Endpoint | Body fields | Price |
|---|---|---|
| `POST /v1/voice/call` | `to` (required), `task` (required), `from`, `max_duration` | $0.54 per phone call |
| `GET /v1/voice/call/{call_id}` | — | Free. The call's status and transcript |

#### Exa web search

Search the web by meaning, read pages, and get answers with sources. Billed: per call, or per URL read.

| Endpoint | Body fields | Price |
|---|---|---|
| `POST /v1/exa/search` | `query` (required), `numResults`, `category`, `includeDomains`, `excludeDomains` | $0.01 per call |
| `POST /v1/exa/find-similar` | `url` (required), `numResults` | $0.01 per call |
| `POST /v1/exa/contents` | `urls` (required) | $0.002 per URL |
| `POST /v1/exa/answer` | `query` (required) | $0.01 per call |

#### Prediction markets

Markets, prices, trades and wallets on Polymarket, Kalshi and others. Billed: per call.

| Endpoint | Body fields | Price |
|---|---|---|
| `GET /v1/pm/polymarket/markets` | — | $0.0075 per call |
| `GET /v1/pm/polymarket/markets/keyset` | — | $0.0075 per call |
| `GET /v1/pm/polymarket/events` | — | $0.0075 per call |
| `GET /v1/pm/polymarket/events/keyset` | — | $0.0075 per call |
| `GET /v1/pm/polymarket/crypto-updown` | — | $0.0075 per call |
| `GET /v1/pm/polymarket/market-price/{token_id}` | — | $0.0075 per call |
| `GET /v1/pm/polymarket/candlesticks/{condition_id}` | — | $0.0075 per call |
| `GET /v1/pm/polymarket/candlesticks/token/{token_id}` | — | $0.0075 per call |
| `GET /v1/pm/polymarket/volume-chart/{condition_id}` | — | $0.0075 per call |
| `GET /v1/pm/polymarket/orderbooks` | — | $0.0075 per call |
| `GET /v1/pm/polymarket/trades` | — | $0.0075 per call |
| `GET /v1/pm/polymarket/activity` | — | $0.0075 per call |
| `GET /v1/pm/polymarket/markets/{token_id}/volume` | — | $0.0075 per call |
| `GET /v1/pm/polymarket/markets/{condition_id}/open_interest` | — | $0.0075 per call |
| `GET /v1/pm/polymarket/positions` | — | $0.0075 per call |
| `GET /v1/pm/polymarket/leaderboard` | — | $0.0075 per call |
| `GET /v1/pm/polymarket/leaderboard/market/{condition_id}` | — | $0.0075 per call |
| `GET /v1/pm/polymarket/cohorts/stats` | — | $0.0075 per call |
| `GET /v1/pm/polymarket/market/{condition_id}/top-holders` | — | $0.0075 per call |
| `GET /v1/pm/polymarket/wallet/{wallet}` | — | $0.0075 per call |
| `GET /v1/pm/polymarket/wallet/{wallet}/markets` | — | $0.0075 per call |
| `GET /v1/pm/polymarket/wallet/{wallet}/similar` | — | $0.0075 per call |
| `GET /v1/pm/polymarket/wallet/pnl/{wallet}` | — | $0.0075 per call |
| `GET /v1/pm/polymarket/wallet/positions/{wallet}` | — | $0.0075 per call |
| `GET /v1/pm/polymarket/wallet/volume-chart/{wallet}` | — | $0.0075 per call |
| `GET /v1/pm/polymarket/wallets/profiles` | — | $0.0075 per call |
| `GET /v1/pm/polymarket/wallets/filter` | — | $0.0075 per call |
| `GET /v1/pm/polymarket/market/{condition_id}/smart-money` | — | $0.0075 per call |
| `GET /v1/pm/polymarket/markets/smart-activity` | — | $0.0075 per call |
| `GET /v1/pm/kalshi/markets` | — | $0.0075 per call |
| `GET /v1/pm/kalshi/trades` | — | $0.0075 per call |
| `GET /v1/pm/kalshi/orderbooks` | — | $0.0075 per call |
| `GET /v1/pm/binance/candles/{symbol}` | — | $0.0075 per call |
| `GET /v1/pm/binance/ticks/{symbol}` | — | $0.0075 per call |
| `GET /v1/pm/markets/search` | — | $0.0075 per call |
| `GET /v1/pm/limitless/markets` | — | $0.0075 per call |
| `GET /v1/pm/limitless/orderbooks` | — | $0.0075 per call |
| `GET /v1/pm/opinion/markets` | — | $0.0075 per call |
| `GET /v1/pm/opinion/orderbooks` | — | $0.0075 per call |
| `GET /v1/pm/predictfun/markets` | — | $0.0075 per call |
| `GET /v1/pm/predictfun/orderbooks` | — | $0.0075 per call |
| `GET /v1/pm/polymarket/uma/markets` | — | $0.0075 per call |
| `GET /v1/pm/polymarket/uma/market/{condition_id}` | — | $0.0075 per call |
| `GET /v1/pm/polymarket/wallet/identity/{wallet}` | — | $0.0075 per call |
| `POST /v1/pm/polymarket/wallet/identities` | — | $0.0075 per call |
| `GET /v1/pm/polymarket/wallet/{address}/cluster` | — | $0.0075 per call |

#### DefiLlama

DeFi protocols, chains, yields and token prices. Billed: per call.

| Endpoint | Body fields | Price |
|---|---|---|
| `GET /v1/defillama/protocols` | — | $0.005 per call |
| `GET /v1/defillama/protocol/{slug}` | — | $0.005 per call |
| `GET /v1/defillama/chains` | — | $0.005 per call |
| `GET /v1/defillama/yields` | — | $0.005 per call |
| `GET /v1/defillama/prices/{coins}` | — | $0.001 per call |

#### Market prices

Crypto, currency, commodity and US stock prices. Billed: free, or per call for US stocks.

| Endpoint | Body fields | Price |
|---|---|---|
| `GET /v1/crypto/price/{symbol}` | — | Free |
| `GET /v1/crypto/history/{symbol}` | — | Free |
| `GET /v1/crypto/list` | — | Free |
| `GET /v1/fx/price/{symbol}` | — | Free |
| `GET /v1/fx/history/{symbol}` | — | Free |
| `GET /v1/fx/list` | — | Free |
| `GET /v1/commodity/price/{symbol}` | — | Free |
| `GET /v1/commodity/history/{symbol}` | — | Free |
| `GET /v1/commodity/list` | — | Free |
| `GET /v1/stocks/us/price/{symbol}` | — | $0.005 per call |
| `GET /v1/stocks/{market}/list` | — | Free |

#### Blockchain RPC

Read and send on Ethereum, Base, Solana and many other chains. Billed: per RPC call.

| Endpoint | Body fields | Price |
|---|---|---|
| `POST /v1/rpc/{network}` | — | $0.002 per RPC call |
| `POST /v1/solana/rpc` | — | $0.0005 per RPC call |

#### Modal sandboxes

Run Python code in a private sandbox, with a GPU if you ask for one. Billed: per sandbox, by size, GPU and time.

| Endpoint | Body fields | Price |
|---|---|---|
| `POST /v1/modal/sandbox/create` | `image`, `timeout`, `cpu`, `memory`, `gpu` | from $0.01 per call. A GPU, a larger size or a longer life costs more |
| `POST /v1/modal/sandbox/exec` | `sandbox_id` (required), `command` (required), `timeout` | $0.001 per call |
| `POST /v1/modal/sandbox/status` | `sandbox_id` (required) | $0.001 per call |
| `POST /v1/modal/sandbox/terminate` | `sandbox_id` (required) | $0.001 per call |

#### 0x swaps

Token swap prices and quotes. Billed: free.

| Endpoint | Body fields | Price |
|---|---|---|
| `GET /v1/zerox/price` | — | Free |
| `GET /v1/zerox/quote` | — | Free |
| `GET /v1/zerox/gasless/price` | — | Free |
| `GET /v1/zerox/gasless/quote` | — | Free |
| `POST /v1/zerox/gasless/submit` | — | Free |
| `GET /v1/zerox/gasless/status/{trade_hash}` | — | Free |
| `GET /v1/zerox/gasless/approval-tokens` | — | Free |
| `GET /v1/zerox/gasless/chains` | — | Free |
| `GET /v1/zerox/swap/chains` | — | Free |

#### Music, speech and sound

Make music, read text aloud, and create sound effects. Billed: by model and length.

| Endpoint | Body fields | Price |
|---|---|---|
| `POST /v1/audio/generations` | — | from $0.0125 per track |
| `GET /v1/audio/generations/{id}` | — | Free |
| `POST /v1/audio/speech` | — | from $0.04 per 1,000 characters |
| `POST /v1/audio/sound-effects` | — | from $0.05 per clip |
| `GET /v1/audio/models` | — | Free. Every model and its price |
| `GET /v1/audio/voices` | — | Free |

#### Video

Make a video from text or an image. Billed: by model, length and size.

| Endpoint | Body fields | Price |
|---|---|---|
| `POST /v1/videos/generations` | — | from $0.337063 per clip |
| `GET /v1/videos/generations/{id}` | — | Free |
| `POST /v1/videos` | — | from $0.337063 per clip. The same, in OpenAI's shape |
| `GET /v1/videos/{id}` | — | Free |
| `GET /v1/video/models` | — | Free. Every model and its price |

## What a call costs

**The base rate** is what `GET /v1/models` publishes for the model you called (with your key; with no key it lists the standard price): `input` and `output` per million tokens, plus `cache_read` / `cache_write` on the models that have them. The account endpoints above, the catalogue reads and the free models cost nothing.

**There is no per-call fee and no minimum charge on this host.** The x402 transaction fee and the minimum payment exist to make on-chain micropayments viable; a key-metered account settles against credit, not a chain, so both are zero here. You pay metered usage times the rate, and nothing is added to it.

Context length, processing tier and account terms can affect the rate you pay.

### API key credit limits

API keys default to using the account's available credit. In **API Keys → Edit**,
set an optional cumulative USD limit for one key. It counts spend on requests
admitted after the limit is saved, across billing periods.

**The limit is checked when a call is admitted.** Each priced call holds its
full quote, the most the call can cost, against the account and the key in one
transaction. If the quote is above what the key has left, the call returns
`402 KEY_CREDIT_LIMIT_REACHED` and nothing is charged. Because the hold is the
full quote, a key can be refused a large call while a small amount of its limit
is still unspent.

**An admitted call is always charged its real cost.** Responses and streams are
delivered as for any other key. The key's recorded spend can end slightly above
its limit in two cases: a call cost more than its quote, or an async job
finished after its hold expired.

At zero available credit, the gateway refuses new execution requests on the
key, including free models. Billing reads and polls of accepted jobs stay
available.

Set a new total in **Edit** to raise or lower the limit. Recorded spend and
open holds still count against the new limit. A total of $0 pauses new
execution on this key. Empty the field to remove the limit; a limit set again
later counts spend from zero. Revoking a key ends its limit. A new or changed
limit takes effect within 30 seconds.

### Limit a key to certain addresses

In **API Keys**, list the IP addresses or CIDR ranges that may use your account,
or one key. A call from anywhere else gets `403 IP_NOT_ALLOWED`. An empty list
allows every address. An added address works within about a second. A removed one
can still pass for up to 30 seconds.

### Long context

Some models reprice above a prompt-token threshold, and **the whole request reprices** — not only the tokens above the line. OpenAI's threshold is 272K, charged at 2× input and 1.5× output for the entire call; other makers set their own, and whether a prompt of exactly the threshold already counts as long differs by maker too.

The thresholds and the long-context rates are per model on the gateway's sheet, `GET https://blockrun.ai/api/pricing`, as the `longContextThreshold`, `longContextThresholdInclusive` and `longContext*Price` fields. The sheet lists them for each model that has them. Where a catalog row from `GET /v1/models` carries `pricing.long_context`, it is the same ladder in the same order: a list of steps, so read the last one whose threshold your prompt cleared. A model that reprices more than once (some do) has more than one entry, and pricing off the first would put you under water above the second.

### Flex

Send `service_tier: "flex"` and the call is billed at **half** the standard rate when the upstream serves it at that tier — half on input, output, cached read and cached write alike, and half the long-context rate above the threshold. Flex queues behind priority traffic, so it is slower on purpose: OpenAI's own SDKs default to a ten-minute timeout for it, and you should raise your client timeout to match.

Flex is opt-in. Send `service_tier: "flex"` to request it.

Four things worth knowing before you build on it:

- **We bill from the tier the response reports, not from the tier you asked for.** Asking is not receiving, and the charge follows what actually happened.
- **An explicit Flex ask is never silently downgraded.** When the upstream has no Flex capacity it answers `429` with `resource_unavailable`; that response carries no usage, so nothing is metered. If the upstream instead answers successfully without reporting `service_tier: "flex"`, the gateway refuses that answer with `502` and code `FLEX_TIER_UNCONFIRMED` (`param: "service_tier"`) rather than serve it at the standard rate; nothing is charged. On a stream the first chunk is checked before any bytes are sent, so a refused stream is a `502`, not a broken stream. Retry with backoff, or drop `service_tier` to take standard processing at the standard rate.
- **Availability is the model provider's decision, and it is a limited beta.** OpenAI publishes the current list on the flex tab of their own pricing page. A Flex ask is refused up front with `400` and code `FLEX_TIER_UNSUPPORTED` (`param: "service_tier"`), before anything is charged, in two cases: the model does not offer Flex at all (`gpt-4.1` and `gpt-4o` families, `o1`, `o3-mini`, `chat-latest`, `gpt-5.3-codex`), or its `openai/` id cannot report the tier it ran at (the `gpt-5.6-*-pro` tiers and `gpt-oss`). It is never answered by a different model. Drop `service_tier` to run those at the standard rate.
- **Check `service_tier` on `GET /v1/usage`.** A row marked `flex` uses the Flex rate, subject to your account terms.

### Fast

On `POST /v1/chat/completions` or `POST /v1/responses`, send
`service_tier: "fast"` or `"priority"` with an eligible OpenAI model.
You can also use a `-fast` model ID such as `openai/gpt-6-luna-fast`.
`GET /v1/models` lists Fast aliases with `service_tier: "fast"` and their prices.

| Luna Fast (USD per million tokens) | Input | Output | Cached input | 30-minute cache writes |
|---|---:|---:|---:|---:|
| Up to 272,000 input tokens | $0.20 | $1.00 | $0.02 | $0.25 |
| Over 272,000 input tokens | $0.40 | $1.50 | $0.04 | $0.50 |

The quote uses each model's published Fast rates. Settlement uses actual token
usage and your account terms. When OpenAI returns `fast`, `priority`, or no tier
for an explicit Fast request, Fast rates apply. When OpenAI returns `default`,
Standard rates apply. The usage row records the base model ID.
A model with a Fast input limit shows it as `max_input_tokens` on its Fast alias.

Accounts with a credit ceiling must cover the full Fast quote before the call.
When the request leaves out an output limit, Fast defaults to 8,192 on Chat
Completions and 32,768 on Responses, subject to the model limit.

Fast requires a foreground request. An unsupported model, a fixed rate for the model on
the account, or a conflicting `service_tier` on the Fast alias returns HTTP
`400` before payment. The Responses API accepts a 30-minute cache TTL. A
12-hour TTL returns `400` whether set as the request default or on a cache
breakpoint. Responses accepts supported caller-executed tools. Tools
such as web search, file search and hosted containers return
`400 unsupported_server_tool` before payment.

Fast is available on `api.blockrun.ai`. The eligibility and pricing shown in
`GET /v1/models` apply to this host.

### If your account has negotiated terms

Account terms apply to the processing tier and context length.

- An **absolute agreed price** per million suppresses long-context and Flex adjustments. A Fast request for that model returns `400 fast_tier_not_contracted`.
- A **percentage discount** applies to the applicable long-context, Flex or Fast rate.

## Images from OpenAI are billed by token

`openai/gpt-image-2`, `openai/gpt-image-2.5-flare`, `openai/gpt-image-2.5-sunburst`, `openai/gpt-image-2.6-flare` and `openai/gpt-image-2.6-sunburst` are metered the way OpenAI meters them: text input, image input and image output tokens at OpenAI's published per-million rates (times your contract margin, or under your provider discount), never a flat price per image. Other image models are billed per image or per token; `billing_mode` on `GET /v1/images/models` says which.

What one image can cost is bounded by `max_per_image` on `GET /v1/images/models`. That amount is held against your balance first, and the charge is the token figure once the image is delivered. `quality` is what moves it: a `low` 1024×1024 is a few hundred output tokens, a `max` one several thousand. The response does not show the charge; `GET /v1/usage` does.

An image request waits for the image and returns it with HTTP `200`. There is nothing to poll. If your client disconnects first, the image is still made and charged: find it with `GET /v1/images`, or fetch it by its id with `GET /v1/images/generations/{request_id}`. Do not resend an image request after a timeout; check there first.

### Editing

`POST /v1/images/edits` takes the OpenAI SDK's multipart form. `/v1/images/image2image` takes JSON.

```bash
curl https://api.blockrun.ai/v1/images/edits \
  -H "Authorization: Bearer brk_live_..." \
  -F 'model=gpt-image-2.5-flare' \
  -F 'prompt=Make the background blue' \
  -F 'image=@input.png'
```

Masks are supported, with up to 16 source images on the GPT Image models, 14 on Nano Banana 2 and later, and 3 on Nano Banana. Uploads are limited to 8 MiB. Send an `Idempotency-Key` header to retry an edit safely: the same key returns the first image and charges nothing more.

GPT Image 2.6 also takes `complexity` (`low`, `medium`, `high`); it does not change the price. SVG and GIF output and `markup` are not offered and return `400` before any charge. OpenAI retired `gpt-image-1` on October 23, 2026; it returns `404`.

### Your image history

`GET /v1/images?limit=20` lists your account's image requests, newest first, free. Pass `next_cursor` back as `cursor` for the next page.

## Refusals

A key whose account cannot pay is refused **before** the call goes upstream, so nothing is charged. The same code appears in `blocked_reason` on `/v1/credits`, so you can check ahead of time.

| Status | `code` | Meaning | Clears when |
|--------|--------|---------|-------------|
| `402` | `BALANCE_EXHAUSTED` | Prepaid credit is spent. | Credit is added in the dashboard. |
| `402` | `CREDIT_LIMIT_REACHED` | Postpaid limit reached. | The limit is raised. |
| `402` | `KEY_CREDIT_LIMIT_REACHED` | This API key's own credit limit cannot cover the call. Other keys on the account are unaffected. | The key's limit is raised or removed in **API Keys → Edit**. |
| `402` | `DAILY_SPEND_CAP` | Your account's opt-in daily cap fired — usually a leaked key or a runaway loop. | Midnight UTC, or support raises the cap. |
| `403` | `ACCOUNT_SUSPENDED` | Account frozen. | Support. |

```json
{"error": {"message": "Balance exhausted — add credit to continue", "type": "insufficient_quota", "code": "BALANCE_EXHAUSTED"}}
```

One exception: **free models** (`billing_mode: "free"` in `GET /v1/models`) keep working on an account that is only `BALANCE_EXHAUSTED`. A suspended or capped account is refused for everything.

Concurrent requests see each other: the worst-case cost of each in-flight call is reserved against the balance before it goes upstream, so ten calls arriving together against $1 of credit stop at $1 rather than all passing the same stale check.

## Rate limits

- **Paid calls on a funded account**: the balance is the bound. There is a per-key safety ceiling of 12,000 requests/minute that exists only to stop one burst degrading a shared upstream; you will meet the provider's own limit (`429` with `Retry-After`) long before it.
- **Free discovery** (`GET /v1/models`, `/v1/images/models`, `/v1/audio/voices`, the account endpoints) and **accounts with no billing terms**: 600 requests/minute per key, in a bucket separate from paid traffic, returned as `429` with `code: "rate_limit_exceeded"` and a `Retry-After` header.
- **Model lists with no key** (`GET /v1/models`, `/v1/images/models`, `/v1/audio/models`, `/v1/video/models` with no `Authorization`, `x-api-key` or `x-goog-api-key` header): list prices, 120 requests/minute per IP address, same `429`. A key that is sent but wrong is still `401`.

## Errors

The envelope is OpenAI's. `code` is the field to switch on.

| Status | `code` | When |
|--------|--------|------|
| `400` | `invalid_json_body` | Body is not JSON |
| `400` | `invalid_parameter` | A bad `window`, `from`, `to` on the usage endpoints — `param` names it |
| `400` | `unpriceable_request` | The `model` is not one this service publishes; the message names the catalogue to check |
| `401` | `invalid_api_key` | Missing or unknown key |
| `403` | `IP_NOT_ALLOWED` | The caller's address is not on the key's or account's list |
| `403` | `feature_not_enabled` | A feature turned on per account, such as voice sessions |
| `402` / `403` | see [Refusals](#refusals) | |
| `404` | `model_retired` | The provider shut the model down; the message names a replacement |
| `404` | `unsupported_endpoint` | Not a `/v1` path the gateway serves |
| `404` | `wrong_host` | You called `user.blockrun.ai/v1/*` or `api.blockrun.ai/` outside `/v1` |
| `413` | `request_too_large` | Body over the size limit named in the message |
| `429` | `rate_limit_exceeded` | Per-key limit on free discovery |
| `502` | `upstream_unavailable`, `empty_upstream_response` | Provider fault; nothing charged; retry |

**A free model that cannot answer right now** (its free capacity is full, its provider is throttling it, or your account's free-model limit is reached) still answers `429` with the same `code`, `retry-after` and message as before. On `/v1/chat/completions` the message then ends with one more sentence, and the body carries a `recommendation` object: a paid model that covers the request, at your account's price. If your key has credit, the sentence names the model and its price. If it has none, it also says where to add credit. Nothing is charged for the refused call.

Every response carries `x-blockrun-request-id`. Quote it in support requests.

Three request-id headers can appear on a response, and they name three different hops:

| Header | Names |
|--------|-------|
| `x-blockrun-request-id` | This call, at this API. Always present. The `request_id` on your ledger row, and the id to quote to us. |
| `x-blockrun-gateway-request-id` | The routing hop behind this API. Present on routed calls; we store it beside your row, so you do not need to. |
| `x-request-id` (OpenAI-style) / `request-id` (Anthropic-style) | The model provider's own id for the call, when the provider returned one. This is the id to quote to the provider if you take a question to them directly. On a response with no provider hop (a `401`, a `404`, a refusal) it falls back to `x-blockrun-request-id`. |

## Dashboard

[user.blockrun.ai/dashboard](https://user.blockrun.ai/dashboard) shows the same balance and ledger these endpoints return, and is where you mint and revoke keys, limit what a key may spend and where it may be used from, add credit, and set a daily spend cap. Its [Tools page](https://user.blockrun.ai/dashboard/tools) lists every service your key can call. The API is the source of truth for automation; the dashboard is a view of the same numbers.
