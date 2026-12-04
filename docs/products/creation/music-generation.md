---
title: Music Generation — Claude Code skill
description: Generate AI music via ElevenLabs, Google Lyria and MiniMax — lyrics, instrumental or style prompts, paid per call in USDC, no API keys.
---

# music-generation

AI music generation via micropayments. No API keys needed.

Generate songs, clips and full-length tracks with lyrics, instrumental, or custom style prompts — four models on one endpoint, paid per call in USDC.

:::note
MiniMax always generates a ~3 minute track and takes 1-3 minutes. Lyria 3.5 usually takes 15-60 seconds, Lyria 3 Clip about 15, and ElevenLabs Music a few seconds. Plan accordingly.
:::

## Available Models

| Model | Price (incl. fee) | Notes |
|-------|-------|-------|
| elevenlabs/music-v2.5 | $0.0025 per second of `duration_seconds` + $0.001 (30s = $0.076) | Exactly the length you ask, generated in seconds; no custom lyrics |
| google/lyria-3.5 | $0.081 / song | Google's flagship — full songs with vocals and lyrics, up to a few minutes |
| google/lyria-3-clip | $0.041 / clip | 30-second clips, vocals or instrumental |
| minimax/music-2.5+ | $0.20 / track | MiniMax flagship — supports lyrics, instrumental, and style prompts; ~3 min |

## Endpoint

```
POST /api/v1/audio/generations
```

## Request

```json
{
  "model": "minimax/music-2.5+",
  "prompt": "upbeat synthwave with warm neon pads and a driving beat",
  "instrumental": true,
  "duration_seconds": 30
}
```

### Parameters

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `model` | string | No | `elevenlabs/music-v2.5`, `google/lyria-3.5`, `google/lyria-3-clip` or `minimax/music-2.5+` (default) |
| `prompt` | string | Yes | Music style, mood, or description |
| `instrumental` | boolean | No | Generate without vocals (default: false) |
| `lyrics` | string | No | Custom lyrics. Cannot be used with `instrumental: true` (returns `400`), and not accepted by `elevenlabs/music-v2.5` (returns `400` before payment). Omit it and leave `instrumental` false to get auto-generated lyrics. |
| `duration_seconds` | integer | No | Length 5-240s (default: 30). ElevenLabs Music is exactly this long and priced on it; Lyria 3.5 follows it approximately; Lyria 3 Clip is always 30s; MiniMax ignores it (~3 min). |

## Response

```json
{
  "created": 1775488202,
  "model": "minimax/music-2.5+",
  "data": [
    {
      "url": "https://...",
      "duration_seconds": 186
    }
  ]
}
```

Successful responses use a BlockRun-hosted backup URL. Download the track if you need your own durable copy.

:::warning{title="Set a long client timeout"}
Generation typically takes 1–3 minutes. Handle `202` plus `poll_url`: the POST hands off after about 60 seconds (about 10 seconds if you send `Prefer: respond-async`). Poll the same job rather than submitting another paid generation — see the poll loop in the [Music Generation API](../../api-reference/music-generation.md#direct-api-python).
:::

## Payment

Same x402 flow as all BlockRun endpoints:

1. Call without payment → 402 with price + payment requirements
2. Sign USDC authorization locally (EIP-712)
3. Call again with `X-Payment` header → music generated + payment settled

```json
// 402 response body
{
  "x402Version": 2,
  "accepts": [{ "scheme": "exact", "network": "eip155:8453", "amount": "200000", "asset": "0x8335…", "payTo": "0x…", "maxTimeoutSeconds": 600 }],
  "error": "Payment Required",
  "price": { "amount": "0.200000", "currency": "USD" },
  "generation_info": {
    "output_duration": "~3 minutes of audio per track",
    "generation_time": "~2 minutes to generate"
  },
  "paymentInfo": { "network": "base", "asset": "USDC", "x402Version": 2 }
}
```

## Usage

::::tabs

:::tab{label="Python"}
```python
import blockrun_llm
from blockrun_llm.x402 import parse_payment_required, create_payment_payload
from eth_account import Account
import requests

wallet_key = blockrun_llm.load_wallet()
account = Account.from_key(wallet_key)

# Step 1: get payment requirements
resp = requests.post(
    "https://blockrun.ai/api/v1/audio/generations",
    json={"model": "minimax/music-2.5+", "prompt": "chill lo-fi beats", "instrumental": True},
)
pr = parse_payment_required(resp.headers["PAYMENT-REQUIRED"])
acc = pr["accepts"][0]

# Step 2: sign & pay
payload = create_payment_payload(
    account=account,
    recipient=acc["payTo"],
    amount=str(acc["amount"]),
    network=acc["network"],
    resource_url=pr["resource"]["url"],
    resource_description="BlockRun music generation",
    max_timeout_seconds=acc["maxTimeoutSeconds"],
    extra=acc.get("extra"),
)

# Step 3: generate (takes 1-3 minutes)
result = requests.post(
    "https://blockrun.ai/api/v1/audio/generations",
    json={"model": "minimax/music-2.5+", "prompt": "chill lo-fi beats", "instrumental": True},
    headers={"X-Payment": payload},
    timeout=200,
)
# A 202 means the track outlived the inline window: poll result.json()["poll_url"]
# with the same wallet (full loop in the Music Generation API reference).
track_url = result.json()["data"][0]["url"]
print(f"Track: {track_url}")
print(f"Tx: {result.headers['X-Payment-Receipt']}")
```
:::

:::tab{label="curl"}
```bash
# Step 1: get 402
curl -s -X POST https://blockrun.ai/api/v1/audio/generations \
  -H "Content-Type: application/json" \
  -d '{"model": "minimax/music-2.5+", "prompt": "epic orchestral film score", "instrumental": true}'

# Step 2: pay and generate (use SDK for signing)
```
:::

::::

## Via BlockRun MCP (Claude Code)

```bash
claude mcp add blockrun -s user -- npx -y @blockrun/mcp@latest
```

Then in Claude:

```
Generate an upbeat pop track with lyrics about crypto and the future
```

```
Create an instrumental ambient track for a meditation app
```

## Limitations

- **Output is always ~3 minutes** — MiniMax does not support duration control
- **Generation takes 1-3 minutes** — do not set client timeout below 200s
- **MP3 only** — no WAV output currently
- **1 track per request** — batching not supported
- **No image reference inputs** — prompt-only generation

## Pricing Details

| Model | BlockRun Price |
|-------|----------------|
| elevenlabs/music-v2.5 | $0.0025 per second of `duration_seconds` + $0.001 transaction fee per call |
| google/lyria-3.5 | $0.081/song ($0.08 Google price + $0.001 transaction fee) |
| google/lyria-3-clip | $0.041/clip ($0.04 Google price + $0.001 transaction fee) |
| minimax/music-2.5+ | $0.20/track ($0.199 service price + $0.001 transaction fee) |

Prices in USD, paid in USDC on Base network. Minimum charge is $0.001/request ($0.002 all-in with the transaction fee).

## Wallet Requirements

Funded wallet on Base mainnet. Recommended balance: $5+ for ~25 tracks.

```bash
# Print your wallet address (check its USDC balance on Basescan)
python3 -c "from blockrun_llm import get_wallet_address; print(get_wallet_address())"
```

## Troubleshooting

### "Music generation timed out"
Generation typically takes 1–3 minutes. Follow the original `poll_url`; submitting a new authorization starts another billable request.

### "Payment verification failed"
Insufficient USDC balance. Check your wallet on [Basescan](https://basescan.org).

### "Cannot specify lyrics when instrumental=true"
Remove `lyrics` field or set `instrumental: false`.

## What's next?

::::cards

:::card{title="Image generation (nano-banana)" href="nano-banana.md" icon="Image"}
Generate images via micropayments with the same x402 flow.
:::

:::card{title="Wallet setup" href="../../getting-started/wallet-setup.md" icon="Wallet"}
Fund a Base wallet to start generating tracks.
:::

:::card{title="API endpoint" href="https://blockrun.ai/api/v1/audio/generations" icon="Code"}
The live `/api/v1/audio/generations` endpoint.
:::

::::
