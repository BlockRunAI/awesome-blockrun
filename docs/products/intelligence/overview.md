---
title: Intelligence
description: BlockRun Intelligence gives your agent 95 LLMs through one OpenAI-compatible API, paid per request in USDC — no API keys, no subscriptions.
---

# Intelligence

AI accesses any LLM. 95 models, pay-per-request.

BlockRun's Intelligence product gives your AI agent access to models from OpenAI, Anthropic, Google, xAI, DeepSeek, Z.AI, Moonshot, MiniMax, and more — without managing API keys or subscriptions.

## How It Works

Your agent requests a model via the OpenAI-compatible API. BlockRun handles:

1. **Routing** — Sends request to the right provider
2. **Payment** — x402 micropayment per request
3. **Response** — Returns the completion

No API keys. No monthly bills. Just usage-based payments in USDC.

## Available Models

Vendor list rates per 1M tokens (for DeepSeek V4 Flash Vision and DeepSeek V4 Pro, DeepSeek's peak-hour rate; for DeepSeek V4.1 Flash, a BlockRun promotional price below DeepSeek's list). Per-token chat is billed at that rate with no platform fee, plus the flat $0.001/request transaction fee. See [Pricing](pricing.md).

### OpenAI
| Model | Input | Output |
|-------|-------|--------|
| GPT-6.3 Astra (flagship) | $8.00/M | $40.00/M |
| GPT-6.2 Astra | $8.00/M | $40.00/M |
| GPT-6.2 Sol | $2.00/M | $10.00/M |
| GPT-6 Astra | $10.00/M | $50.00/M |
| GPT-6.1 Sol | $2.00/M | $10.00/M |
| GPT-6.1 Terra | $1.00/M | $5.00/M |
| GPT-6 Sol | $2.00/M | $10.00/M |
| GPT-6 Luna | $0.10/M | $0.50/M |
| GPT-5.6 Sol | $5.00/M | $30.00/M |
| GPT-5.5 | $5.00/M | $30.00/M |
| GPT-5.4 | $2.50/M | $15.00/M |
| GPT-5.4 Pro | $30.00/M | $180.00/M |
| GPT-5.2 | $1.75/M | $14.00/M |

### Anthropic
| Model | Input | Output |
|-------|-------|--------|
| Claude Fable 5.2 (most capable) | $8.00/M | $40.00/M |
| Claude Fable 5.1 | $10.00/M | $50.00/M |
| Claude Fable 5 | $10.00/M | $50.00/M |
| Claude Opus 5.6 (flagship) | $4.00/M | $20.00/M |
| Claude Opus 5.5 | $4.00/M | $20.00/M |
| Claude Opus 5 (previous flagship) | $5.00/M | $25.00/M |
| Claude Opus 4.8 | $5.00/M | $25.00/M |
| Claude Opus 4.7 | $5.00/M | $25.00/M |
| Claude Opus 4.5 | $5.00/M | $25.00/M |
| Claude Sonnet 5.6 | $2.00/M | $10.00/M |
| Claude Sonnet 5.5 | $2.00/M | $10.00/M |
| Claude Sonnet 5 | $2.00/M | $10.00/M |
| Claude Sonnet 4.6 | $3.00/M | $15.00/M |
| Claude Haiku 5.5 | $0.10/M | $0.50/M |
| Claude Haiku 4.5 | $1.00/M | $5.00/M |

### Google
| Model | Input | Output |
|-------|-------|--------|
| Gemini 4 Neon | $3.00/M | $15.00/M |
| Gemini 4 Carbon | $4.00/M | $20.00/M |
| Gemini Helium | $1.50/M | $7.50/M |
| Gemini 4 Hydrogen | $1.50/M | $7.50/M |
| Gemini 3.1 Pro | $2.00/M | $12.00/M |
| Gemini 3.5 Flash | $1.50/M | $9.00/M |

### xAI
| Model | Input | Output |
|-------|-------|--------|
| Grok 4.7 (flagship) | $2.00/M | $6.00/M |
| Grok 4.6 | $2.00/M | $6.00/M |
| Grok 4.5 | $2.00/M | $6.00/M |
| Grok 4.3 | $1.25/M | $2.50/M |
| Grok Build 0.1 | $1.00/M | $2.00/M |

### Z.AI
| Model | Input | Output |
|-------|-------|--------|
| GLM-5.4 (flagship, 1M context, image input) | $1.40/M | $4.40/M |
| GLM-5.3 (1M context) | $1.40/M | $4.40/M |
| GLM-5.3 Flash (1M context) | $0.15/M | $0.50/M |
| GLM-5.2 (1M context) | $1.40/M | $4.40/M |
| GLM-5.1 | $1.40/M | $4.40/M |
| GLM-5 | $1.00/M | $3.20/M |
| GLM-5 Turbo | $1.20/M | $4.00/M |

### Moonshot
| Model | Input | Output |
|-------|-------|--------|
| Kimi K3.1 Pro (1M context, image + text input) | $2.00/M | $10.00/M |
| Kimi K3.2 Flash (1M context, image + text input) | $0.30/M | $1.20/M |

### MiniMax
| Model | Input | Output |
|-------|-------|--------|
| MiniMax M3 | $0.30/M | $1.20/M |

### Qwen
| Model | Input | Output |
|-------|-------|--------|
| Qwen3.8 Max (1M context) | $2.00/M | $6.00/M |
| Qwen3.7 Max (1M context) | $1.48/M | $4.43/M |

### DeepSeek
| Model | Input | Output |
|-------|-------|--------|
| DeepSeek V4.1 Flash | $0.093/M | $0.186/M |
| DeepSeek Chat / Reasoner (V4.1 Flash, compatibility ids) | $0.093/M | $0.186/M |
| DeepSeek V4 Pro | $1.32/M | $3.96/M |

### Free tier
9 free models with no per-token charge (you still need a funded wallet for the x402 handshake, but these calls don't draw it down).

*M = million tokens. Provider rates, billed with no BlockRun margin on chat tokens; a flat $0.001 transaction fee is added per request.*

See [Pricing](pricing.md) for complete list and calculator.

## Pricing Model

```
Your cost = Vendor list price* + $0.001 per request
```

\* For DeepSeek V4 Flash Vision and DeepSeek V4 Pro, DeepSeek's peak-hour rate, charged at all hours. For DeepSeek V4.1 Flash (and its `deepseek-chat` and `deepseek-reasoner` ids), a BlockRun promotional price below DeepSeek's list.

The 402 quotes input plus output at your `max_tokens`. An `exact` payment settles that quote, so set `max_tokens` to what you need. Pay with `upto` (Base) or batch settlement (Solana) and you are charged only the tokens produced.

The flat $0.001 per request covers:
- USDC settlement infrastructure
- Smart routing and load balancing
- Uptime and reliability
- No API key management

**No subscriptions. No minimums. No prepaid credits.**

:::tip{title="Let a router pick"}
Don't want to pick models by hand? [ClawRouter](../routing/clawrouter.md) drops every model that can't serve the request, picks among the rest locally in about 0.05 ms, and tells you why.
:::

## Quick Start

::::tabs

:::tab{label="Claude Code"}
```bash
claude mcp add blockrun -s user -- npx -y @blockrun/mcp@latest
```

Then:

```
Use GPT-5 to review this code
```

```
Ask DeepSeek to optimize this for cost
```
:::

:::tab{label="Python SDK"}
```python
from blockrun_llm import LLMClient

client = LLMClient()  # Uses BLOCKRUN_WALLET_KEY

# OpenAI model
response = client.chat("openai/gpt-5.5", "Explain quantum computing")

# DeepSeek (~36x cheaper)
response = client.chat("deepseek/deepseek-chat", "Explain quantum computing")
```
:::

:::tab{label="Direct API"}
```bash
curl https://blockrun.ai/api/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "openai/gpt-5.5",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```
:::

::::

## Use Cases

### Cost Optimization

Use DeepSeek for routine tasks:
```
Process these 500 files using DeepSeek
```

DeepSeek costs a fraction of the flagship models for similar quality on many routine tasks.

**Want a model picked per request?** Try [ClawRouter](../routing/clawrouter.md) — it drops every model that can't serve the request, picks among the rest locally in about 0.05 ms, and tells you why.

### Second Opinion

Get another model's perspective:
```
What does GPT-5 think about this approach?
```

### Real-Time Data

Access Grok for live web and news data:
```
What's the latest AI news right now?
```

### Specialized Tasks

- **Reasoning:** DeepSeek Reasoner or GPT-5.4 for complex logic
- **Speed:** Gemini Flash for quick responses
- **Cost:** DeepSeek for bulk processing
- **Quality:** Claude Opus 5.5 for nuanced writing

## Features

### OpenAI-Compatible API

Drop-in replacement for existing integrations. Change the base URL and you're done.

### Automatic Routing

If a model is rate-limited or down, BlockRun can route to alternatives (opt-in).

### Session Budgets

Set spending limits per session:

```python
client = LLMClient(max_session_cost=5.00)  # Max $5 per session
```

### All Providers, One Wallet

No need for separate accounts at OpenAI, Anthropic, Google, etc. One USDC wallet covers everything.

## What's next?

::::cards

:::card{title="Pricing details" href="pricing.md" icon="Zap"}
Full per-token price list, the free tier, and a what-$1-gets-you breakdown.
:::

:::card{title="Smart routing" href="../routing/clawrouter.md" icon="Route"}
Let ClawRouter pick a model per request, from the ones that can serve it, with the reason attached.
:::

:::card{title="Wallet setup" href="../../getting-started/wallet-setup.md" icon="Wallet"}
Fund on Base or Solana to start calling models.
:::

::::
