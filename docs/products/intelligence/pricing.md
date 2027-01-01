---
title: Intelligence Pricing
description: BlockRun Intelligence pricing — token prices with no platform fee, a full price list, image rates, and a free tier of 9 models.
---

# Intelligence Pricing

Per-token chat is billed at **the vendor's list price, with no platform fee** (for DeepSeek V4 Flash Vision and DeepSeek V4 Pro, DeepSeek's peak-hour rate; for DeepSeek V4.1 Flash, a BlockRun promotional price below DeepSeek's list). The 402 quotes input plus output at your `max_tokens`. An `exact` payment settles that quote, so set `max_tokens` to what you need. Pay with `upto` (Base) or batch settlement (Solana) and you are charged only the tokens produced. See [How the quote is computed](../../api-reference/chat-completions.md#payment-required-402).

## Pricing Formula

```
Your cost = Provider list price*   (per-token chat; on exact: input + your
                                     full max_tokens)
              + $0.001 / request     (flat x402 transaction fee)
```

\* For DeepSeek V4 Flash Vision and DeepSeek V4 Pro, DeepSeek's peak-hour rate, charged at all hours. For DeepSeek V4.1 Flash (and its `deepseek-chat` and `deepseek-reasoner` ids), a BlockRun promotional price below DeepSeek's list.

The per-token rates on this page, `/api/pricing` and `/v1/models` are the vendor's list price (for DeepSeek V4 Flash Vision and DeepSeek V4 Pro, DeepSeek's peak-hour rate; for DeepSeek V4.1 Flash, a BlockRun promotional price below DeepSeek's list), and that is what you pay: `chatPlatformFeePercent` and `platform_fee_percent` are 0. Media generation is billed at the provider's price with no markup. The flat $0.001 per-request fee covers:
- x402 settlement infrastructure
- Smart routing and reliability
- No API key management
- Instant on-chain payments

## What $1 Gets You

| Model | Approximate Usage |
|-------|------------------|
| GPT-5.5 | ~190K input tokens |
| DeepSeek V4.1 Flash | ~6.8M input tokens |
| Gemini 3.5 Flash | ~635K input tokens |
| Image generation | ~2–60 images |
| **Free tier** (9 models — reasoning, coding, and vision) | **Unlimited (FREE)** |

:::tip{title="Start with the free tier"}
The free tier costs $0 — 9 reasoning, coding, and vision models with no per-token charge. You still need a funded wallet for the x402 handshake, but these calls don't draw it down.
:::

## Full Price List

**Cached input** is the rate for prompt tokens the provider serves from its prompt cache — a repeated system prompt, a long conversation prefix. The provider decides what is a cache hit and reports it in the response usage (`prompt_tokens_details.cached_tokens`). A dash means the provider publishes no separate cached rate, so cached tokens bill at the input rate.

How the cached rate reaches an x402 payment depends on the scheme the client signs:

- **`upto`** — the client signs a ceiling and is charged actual usage after the call. On DeepSeek models, cached tokens are charged at the cached rate; other models bill cached tokens at the input rate. Offered on DeepSeek and Anthropic models, and it needs no ETH (the USDC approval is a gasless signature).
- **`exact`** — the client signs the price quoted before the call. Nobody knows about a cache hit yet, so the quote uses the full input rate. On GPT-6.3 Astra, GPT-6.2 Astra, GPT-6.2 Sol and GPT-6.1 Terra, which write a prompt cache by default at 1.25x input, it uses that write rate; `upto` adds the write premium only on the tokens actually written.

### OpenAI

| Model | Input (per 1M) | Output (per 1M) | Cached input (per 1M) |
|-------|----------------|-----------------|-----------------------|
| GPT-6.3 Astra (flagship) | $8.00 | $40.00 | $0.40 |
| GPT-6.2 Astra | $8.00 | $40.00 | $0.40 |
| GPT-6.2 Sol | $2.00 | $10.00 | $0.10 |
| GPT-6 Astra | $10.00 | $50.00 | $1.00 |
| GPT-6.1 Sol | $2.00 | $10.00 | $0.10 |
| GPT-6.1 Terra | $1.00 | $5.00 | $0.05 |
| GPT-6 Sol | $2.00 | $10.00 | $0.20 |
| GPT-6 Luna | $0.10 | $0.50 | $0.01 |
| GPT-5.6 Sol | $5.00 | $30.00 | $0.50 |
| GPT-5.6 Sol Pro | $5.00 | $30.00 | $0.50 |
| GPT-5.6 Terra | $2.00 | $12.00 | $0.20 |
| GPT-5.6 Terra Pro | $2.00 | $12.00 | $0.20 |
| GPT-5.6 Luna | $0.20 | $1.20 | $0.02 |
| GPT-5.6 Luna Pro | $0.20 | $1.20 | $0.02 |
| GPT-5.5 | $5.00 | $30.00 | $0.50 |
| GPT-5.5 Pro | $30.00 | $180.00 | — |
| GPT-5.4 | $2.50 | $15.00 | $0.25 |
| GPT-5.4 Pro | $30.00 | $180.00 | — |
| GPT-5.4 Mini | $0.75 | $4.50 | $0.075 |
| GPT-5.4 Nano | $0.20 | $1.25 | $0.02 |
| GPT-5.3 Codex | $1.75 | $14.00 | $0.175 |
| GPT-5.2 | $1.75 | $14.00 | $0.175 |
| GPT-5.2 Pro | $21.00 | $168.00 | — |
| GPT-5.1 | $1.25 | $10.00 | $0.125 |
| GPT-4.1 | $2.00 | $8.00 | $0.50 |
| GPT-4.1 Mini | $0.40 | $1.60 | $0.10 |
| GPT-4o | $2.50 | $10.00 | $1.25 |
| GPT-4o Mini | $0.15 | $0.60 | $0.075 |

`openai/chat-latest` (ChatGPT Instant, GPT-5.5) bills at GPT-5.5's rates.

### Anthropic

| Model | Input (per 1M) | Output (per 1M) | Cached input (per 1M) |
|-------|----------------|-----------------|-----------------------|
| Claude Fable 5.2 (most capable) | $8.00 | $40.00 | $0.20 |
| Claude Fable 5.1 | $10.00 | $50.00 | $0.25 |
| Claude Fable 5 | $10.00 | $50.00 | $1.00 |
| Claude Opus 5.6 (flagship) | $4.00 | $20.00 | $0.20 |
| Claude Opus 5.5 | $4.00 | $20.00 | $0.20 |
| Claude Opus 5 (previous flagship) | $5.00 | $25.00 | $0.50 |
| Claude Opus 4.8 | $5.00 | $25.00 | $0.50 |
| Claude Opus 4.7 | $5.00 | $25.00 | $0.50 |
| Claude Opus 4.5 | $5.00 | $25.00 | $0.50 |
| Claude Sonnet 5.6 | $2.00 | $10.00 | $0.10 |
| Claude Sonnet 5.5 | $2.00 | $10.00 | $0.10 |
| Claude Sonnet 5 | $2.00 | $10.00 | $0.20 |
| Claude Sonnet 4.6 | $3.00 | $15.00 | $0.30 |
| Claude Sonnet 4.5 | $3.00 | $15.00 | $0.30 |
| Claude Haiku 5.5 | $0.10 | $0.50 | $0.01 |
| Claude Haiku 4.5 | $1.00 | $5.00 | $0.10 |

Claude Haiku 5.5 prices a prompt over 100K tokens (cache reads and writes included) at $0.50 / $2.50 for the whole request, cache read $0.05.

### Google

| Model | Input (per 1M) | Output (per 1M) | Cached input (per 1M) |
|-------|----------------|-----------------|-----------------------|
| Gemini 4 Neon | $3.00 | $15.00 | $0.15 |
| Gemini 4 Carbon | $4.00 | $20.00 | $0.20 |
| Gemini Helium | $1.50 | $7.50 | $0.075 |
| Gemini 4 Hydrogen | $1.50 | $7.50 | $0.075 |
| Gemini 3.1 Pro | $2.00 | $12.00 | $0.20 |
| Gemini 3.8 Flash | $1.50 | $7.50 | $0.15 |
| Gemini 3.6 Flash | $1.50 | $7.50 | $0.15 |
| Gemini 3.5 Flash | $1.50 | $9.00 | $0.15 |
| Gemini 3 Flash Preview | $0.50 | $3.00 | — |
| Gemini 3.5 Flash Lite | $0.30 | $2.50 | $0.03 |
| Gemini 3.1 Flash Lite | $0.25 | $1.50 | $0.025 |
| Gemini 2.5 Flash Lite | $0.10 | $0.40 | $0.01 |

Gemini 4 Carbon moved to $4.00 / $20.00 (cached $0.20) on 2026-12-01, when Google's introductory $2.00 / $10.00 rate ended; Gemini 4 Neon and Hydrogen have no announced change. Google retired Gemini 4 Argon on 2026-12-15 and answers it with Gemini 4 Carbon, at the same price. Gemini 3.1 Pro doubles the input rate and adds 50% to the output rate above 200K prompt tokens (the whole request reprices), mirroring Google's official long-context pricing — $4.00 in · $18.00 out above the threshold. Flash tiers are flat.

### xAI Grok

| Model | Input (per 1M) | Output (per 1M) | Context | Cached input (per 1M) |
|-------|----------------|-----------------|---------|-----------------------|
| Grok 4.7 (flagship) | $2.00 | $6.00 | 500K | $0.50 |
| Grok 4.6 | $2.00 | $6.00 | 500K | $0.50 |
| Grok 4.5 | $2.00 | $6.00 | 500K | $0.30 |
| Grok 4.3 | $1.25 | $2.50 | 1M | $0.20 |
| Grok Build 0.1 | $1.00 | $2.00 | 256K | $0.20 |

Grok doubles the per-token rates above 200K prompt tokens (the whole request reprices — e.g. Grok 4.7, 4.6 and 4.5 are $4.00 in · $12.00 out above the threshold), mirroring xAI's official long-context tier. Live Search adds one flat surcharge per call: $0.30 on Grok 4.5 / 4.6 / 4.7 / 4.20, $0.12 on Grok 4.3 and below.

### Z.AI

| Model | Input (per 1M) | Output (per 1M) | Context | Cached input (per 1M) |
|-------|----------------|-----------------|---------|-----------------------|
| GLM-5.4 | $1.40 | $4.40 | 1M | $0.26 |
| GLM-5.3 | $1.40 | $4.40 | 1M | $0.26 |
| GLM-5.3 Flash | $0.15 | $0.50 | 1M | $0.03 |
| GLM-5.2 | $1.40 | $4.40 | 1M | $0.26 |
| GLM-5.1 | $1.40 | $4.40 | 200K | $0.26 |
| GLM-5 | $1.00 | $3.20 | 200K | $0.20 |
| GLM-5 Turbo | $1.20 | $4.00 | 200K | — |

### Moonshot

| Model | Input (per 1M) | Output (per 1M) | Context | Cached input (per 1M) |
|-------|----------------|-----------------|---------|-----------------------|
| Kimi K3.1 Pro | $2.00 | $10.00 | 1M | $0.20 |
| Kimi K3.2 Flash | $0.30 | $1.20 | 1M | $0.006 |

### MiniMax

| Model | Input (per 1M) | Output (per 1M) | Cached input (per 1M) |
|-------|----------------|-----------------|-----------------------|
| MiniMax M3 | $0.30 | $1.20 | — |
| MiniMax M2.7 | $0.30 | $1.20 | — |

### Qwen

| Model | Input (per 1M) | Output (per 1M) | Cached input (per 1M) |
|-------|----------------|-----------------|-----------------------|
| Qwen3.8 Max | $2.00 | $6.00 | — |
| Qwen3.7 Max | $1.48 | $4.43 | — |
| Qwen3.7 Plus | $0.32 | $1.28 | — |
| Qwen3.7 Flash | $0.03 | $0.13 | — |
| Qwen3.8 Flash | $0.15 | $0.47 | — |

Qwen3.7 Plus reprices to $0.96 in · $3.84 out from 256K prompt tokens; Qwen3.7 Flash steps to $0.10 · $0.40 from 32K and $0.20 · $0.80 from 256K (the whole request reprices).

### Tencent

| Model | Input (per 1M) | Output (per 1M) | Cached input (per 1M) |
|-------|----------------|-----------------|-----------------------|
| Tencent Hy4 Preview | $0.834 | $2.501 | — |

### Poolside

| Model | Input (per 1M) | Output (per 1M) | Cached input (per 1M) |
|-------|----------------|-----------------|-----------------------|
| Laguna S 2.1 | $0.09 | $0.18 | — |

### Mistral

| Model | Input (per 1M) | Output (per 1M) | Cached input (per 1M) |
|-------|----------------|-----------------|-----------------------|
| Mistral Large 4 | $0.70 | $2.10 | $0.07 |

### DeepSeek

| Model | Input (per 1M) | Output (per 1M) | Cached input (per 1M) |
|-------|----------------|-----------------|-----------------------|
| DeepSeek V4.1 Flash | $0.093 | $0.186 | $0.005 |
| DeepSeek Chat (V4.1 Flash, compatibility id) | $0.093 | $0.186 | $0.005 |
| DeepSeek Reasoner (V4.1 Flash, thinking on) | $0.093 | $0.186 | $0.005 |
| DeepSeek V4 Flash Vision (image input) | $0.30 | $1.20 | $0.007 |
| DeepSeek V4 Pro | $1.32 | $3.96 | $0.21 |

DeepSeek V4 Flash Vision and DeepSeek V4 Pro are priced at DeepSeek's peak-hour list rate at all hours (DeepSeek's own off-peak rate is half), and their cached-input rate is ours, above DeepSeek's. DeepSeek's peak hours are 01:00–04:00 and 06:00–10:00 UTC, Monday to Friday. The three V4.1 Flash rows are a BlockRun promotional price, below DeepSeek's list (off-peak $0.15 / $0.60, cached $0.003), cached input included.

### Free Tier (9 models)

The free tier is 9 reasoning, coding, and vision models with no per-token
charge. The lineup is kept current by a self-healing health gate that routes
around any model whose upstream is temporarily unavailable and auto-recovers
it, so existing calls keep working. All free-tier models are `FREE` for both
input and output — call `GET /api/v1/models` for the current live list.

## Image Generation

Image prices are the provider's price with no markup; the flat $0.001 transaction fee is added per call.

| Model | Price per Image |
|-------|-----------------|
| ChatGPT Images 2.0 (1024x1024) | $0.06 |
| ChatGPT Images 2.0 (wide/tall) | $0.12 |
| GPT Image 2.5 Flare / Sunburst (1024x1024) | $0.28 |
| GPT Image 2.5 Flare / Sunburst (wide/tall) | $0.56 |
| Nano Banana | $0.05 |
| Nano Banana 2 | $0.09 |
| Nano Banana 2 Lite | $0.05 |
| Nano Banana 2.1 | $0.07 |
| Nano Banana 3 (1024²) | $0.07 |
| Nano Banana 3 (2048²) | $0.09 |
| Nano Banana Pro (up to 2048²) | $0.17 |
| Nano Banana Pro (4K) | $0.30 |
| Seedream 5.0 Pro (up to 2048x1024) | $0.045 |
| Seedream 5.0 Pro (2K and above) | $0.09 |
| CogView-4 (up to 1344x768) | $0.015 |
| CogView-4 (1440x1440) | $0.02 |
| Grok Imagine | $0.02 |
| Grok Imagine 2.0 | $0.04 |
| Grok Imagine Pro | $0.06 |

Other media, before the $0.001 fee: video from **$0.05/sec**, music **$0.199/track**, text-to-speech from **$0.04 per 1k characters**, sound effects **$0.05/generation**. See [Models](../../api-reference/models.md) for every media SKU.

## Decisions (typed judgments)

[Decisions](../../api-reference/decisions.md) answers yes/no, choice and rubric questions about one input with a probability for each. Only input tokens are billed; there is no output charge.

| Model | Input (per 1M tokens) | Output | Questions per call |
|-------|----------------------|--------|--------------------|
| Gemini Decision 1 (`gemini-decision-1`, Google) | $0.10 | not billed | up to 1,000 |
| gpt-6-luna (`gpt-6-luna`, OpenAI) | $0.10 ($0.20 past 272K tokens) | not billed | up to 64 |

Paying per call adds the $0.001 per-call fee to the quoted token cost, and a Gemini Decision 1 call costs at most $0.027215. With an API key on api.blockrun.ai, the reported input tokens are paid from credit plus your account margin, with no per-call fee.

## Cost Comparison: BlockRun vs Direct

| Provider | Direct Pricing | BlockRun | Difference |
|----------|---------------|----------|------------|
| OpenAI GPT-5.4 | $2.50/$15.00 | $2.50/$15.00 | 0% platform fee, +$0.001/request |
| Anthropic Claude Opus 5.6 | $4.00/$20.00 | $4.00/$20.00 | 0% platform fee, +$0.001/request |
| Anthropic Claude Opus 5.5 | $4.00/$20.00 | $4.00/$20.00 | 0% platform fee, +$0.001/request |
| Anthropic Claude Sonnet 5.5 | $2.00/$10.00 | $2.00/$10.00 | 0% platform fee, +$0.001/request |
| Anthropic Claude Sonnet 5 | $2.00/$10.00 | $2.00/$10.00 | 0% platform fee, +$0.001/request |
| Anthropic Claude Sonnet 4.6 | $3.00/$15.00 | $3.00/$15.00 | 0% platform fee, +$0.001/request |
| DeepSeek V4.1 Flash | $0.30/$1.20 peak, half off-peak | $0.093/$0.186 | Promotional price, +$0.001/request |

Chat is billed at the provider's list rate (for DeepSeek V4 Flash Vision and DeepSeek V4 Pro, DeepSeek's peak-hour rate; for DeepSeek V4.1 Flash, a BlockRun promotional price below DeepSeek's list), plus only a flat $0.001 transaction fee per request, and you get:
- No API key management
- No monthly invoices
- No prepaid credits
- One wallet for all providers
- Instant per-request settlement

## Budget Management

### Session Budgets

```python
from blockrun_llm import LLMClient

# Limit spending per session
client = LLMClient(max_session_cost=5.00)
```

### Check Balance

```python
balance = client.get_balance()
print(f"${balance} USDC remaining")
```

### Track Spending

```python
# Get usage stats
usage = client.get_spending()
print(f"Spent: ${usage['total_usd']}")
print(f"Requests: {usage['calls']}")
```

## Cost Optimization Tips

### 0. Let ClawRouter pick per request

[ClawRouter](../routing/clawrouter.md) drops every model that can't serve the request, picks among the rest locally in about 0.05 ms, and tells you why. It doesn't promise a saving: measure cost per successful task on your own work (the public benchmark is [CostToSolve](https://github.com/BlockRunAI/CostToSolve)).

```
/model blockrun/auto
```

ClawRouter does all the optimization below automatically.

### 1. Use Cheaper Models for Routine Tasks

```python
# Expensive
response = client.chat("openai/gpt-5.5", "Summarize this text")

# ~36x cheaper, similar quality
response = client.chat("deepseek/deepseek-chat", "Summarize this text")
```

### 2. Use Flash Models for Speed

```python
# For quick, simple tasks
response = client.chat("google/gemini-3.6-flash", prompt)
```

### 3. Match Model to Task

| Task | Recommended Model | Why |
|------|------------------|-----|
| Bulk processing | DeepSeek | Cheapest |
| Quick responses | Gemini 3.5 Flash | Fast + cheap |
| Complex reasoning | DeepSeek Reasoner, Claude Opus 5.5 | Best quality |
| Code generation | GPT-5.4, Claude Sonnet 4.6 | Good balance |
| Real-time data | Grok | Web & news access |

### 4. Optimize Prompts

Shorter prompts = fewer input tokens = lower cost.

## What you don't pay

- **No subscriptions**
- **No prepaid credits**
- **No minimum top-up**
- **No overage charges**
- **No rate limit fees**

The rates on this page are the providers' own published prices (for DeepSeek
V4 Flash Vision and DeepSeek V4 Pro, DeepSeek's peak-hour rate, and our own
cached-input rate; for DeepSeek V4.1 Flash, a BlockRun promotional price below
DeepSeek's list), and that is what you pay: no platform fee on chat and no markup on media, only the flat
$0.001 transaction fee per request.

## Payment Details

- **Currency:** USDC on Base or Solana
- **Settlement:** On-chain. Base payments and Solana exact payments settle on-chain per call; Solana batch payments settle together in periodic sweeps.
- **Verification:** [Basescan](https://basescan.org) / [Solscan](https://solscan.io)

## What's next?

::::cards

:::card{title="Intelligence overview" href="overview.md" icon="Brain"}
How the OpenAI-compatible API works and which model fits each task.
:::

:::card{title="Smart routing" href="../routing/clawrouter.md" icon="Route"}
A model per request, picked locally from the ones that can serve it, with the reason attached.
:::

:::card{title="Wallet setup" href="../../getting-started/wallet-setup.md" icon="Wallet"}
Fund on Base or Solana to start calling models.
:::

::::
