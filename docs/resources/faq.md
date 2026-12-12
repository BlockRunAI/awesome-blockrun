---
title: FAQ
description: Common questions about BlockRun — what it is, how x402 payments work, supported models and frameworks, wallet security, and troubleshooting.
---

# FAQ

Frequently asked questions about BlockRun — payments, products, models, wallets, and troubleshooting.

## General

### What is BlockRun?

BlockRun is economic infrastructure for AI agents. It provides:
- **Trading** — Franklin's built-in trading tools: live signals, paper trading, Polymarket bets, and a trade-plan gate for real money
- **Creation** — generate images, video, music, and speech, paid per output
- **Intelligence** — Access to 91 chat models via x402 micropayments
- **Routing** — ClawRouter picks a model locally, in under 1ms, from the ones that can serve the request, and says why

### What makes BlockRun different?

| Traditional | BlockRun |
|-------------|----------|
| API keys per provider | One wallet for all |
| Monthly subscriptions | Pay-per-request |
| Account management | Just fund and use |
| Complex billing | On-chain transparency |

### Is BlockRun free?

- **Trading (Franklin):** Free and open source — you pay only for the market data and models the tools use
- **Creation:** Pay-per-use — images from about $0.016, video from $0.05/sec, music $0.0025/s (ElevenLabs) or $0.041–$0.20 per track (Lyria, MiniMax), text-to-speech $0.04–0.08 per 1k chars (Seed Audio $0.003 per second of audio)
- **Intelligence:** Vendor list price on per-token chat (for DeepSeek V4 Flash Vision and DeepSeek V4 Pro, DeepSeek's peak-hour rate; for DeepSeek V4.1 Flash, a BlockRun promotional price below DeepSeek's list) with **no platform fee**, plus a flat $0.001 transaction fee per request. Media is billed at the provider's price with no markup; Live Search is a flat price per call.
- **Free tier:** 9 free chat, reasoning and vision models with no per-token charge

## Products

### How does trading work?

Trading is built into the Franklin agent — there is no separate package to install (the earlier `alpha-mcp` server is retired). Franklin can:
- Analyze markets (`TradingSignal`: RSI, MACD, Bollinger Bands computed locally from live data; `TradingMarket` for crypto, FX and commodities)
- Paper-trade at live prices with a persistent portfolio and journal
- Research prediction-market odds and place real Polymarket bets
- Propose real-money `TradePlan`s that nothing executes until you approve

It's free and open source. See [Trading Overview](../products/trading/overview.md).

### What is nano-banana?

nano-banana is the image-generation capability — Nano Banana, GPT Image, CogView-4, or Grok Imagine via micropayments. See [nano-banana](../products/creation/nano-banana.md). The original `nano-banana-blockrun` Claude Code skill repo is archived; use the `blockrun_image` tool in [blockrun-mcp](https://github.com/BlockRunAI/blockrun-mcp) or the [GPT-Image-2 / SeeDance skill](https://github.com/BlockRunAI/Claude-Code-GPT-IMAGE2-SeeDance-BlockRun) instead.

### What is ClawRouter?

ClawRouter is the open-source LLM router for autonomous agents — it classifies each request locally, drops every model that can't serve it, and picks among the rest in under 1ms with the reason attached, paying per request in USDC on Base or Solana. It ships as an OpenClaw plugin and as ports for Hermes, DeepSeek Harness, Codex and the OKX OnchainOS wallet. See [ClawRouter](../products/routing/clawrouter.md) and the [Ecosystem](ecosystem.md).

### What is Franklin?

Franklin is the AI agent with a wallet — it holds USDC and spends it autonomously across every model and paid API to get work done, with budgets and guardrails. See [Franklin](../products/franklin.md).

### Can I use an API key instead of a wallet?

Yes. Sign in at **user.blockrun.ai**, mint an API key (`brk_live_…`), fund the account with prepaid credit or a monthly invoice, and call `https://api.blockrun.ai/v1` with Bearer auth — billed at exact usage, no per-call minimum or fee. See [Enterprise API](../getting-started/enterprise-api.md). Everyone else pays per call from a wallet; no API key is ever required.

## Payments

### How do payments work?

BlockRun uses the x402 protocol:
1. Request a service
2. Receive `HTTP 402 Payment Required` with price
3. Your SDK signs a USDC authorization locally
4. Payment settles on-chain, you receive the service

### What currency is accepted?

USDC — on **Base** (`blockrun.ai`) or **Solana** (`sol.blockrun.ai`), both live. `nano.blockrun.ai` also accepts gas-free, batched USDC via Circle Gateway on Polygon, Arbitrum, Optimism and Unichain.

### What's the minimum to get started?

$1 is enough for testing. Recommended: $5-20 for regular usage.

### How do I fund my wallet?

Send USDC to your wallet address on Base (or Solana):
- [Coinbase](https://coinbase.com) — Direct withdrawal to Base or Solana
- [Base Bridge](https://bridge.base.org) — Bridge from Ethereum
- [Uniswap](https://app.uniswap.org) — Swap on Base
- `POST /api/v1/onramp/token` — a free Coinbase Onramp link for a Base wallet (`blockrun fund` in the CLI)

### What if a request fails?

A failed chat, media or search call is not charged: payment settles only when a result comes back. Raw multi-chain RPC is the exception — you pay for the upstream round trip. If an RPC call fails on our side (the node is down, times out, or returns a JSON-RPC `-32603`) it doesn't settle; if the node rejects what you sent (unknown method, invalid params, a reverted call) it does, because we made the call on your behalf. Requests we can reject locally, before contacting anyone, are always free.

### Can I get a refund?

Payments are on-chain and final, like any blockchain transaction.

## Trading

### Is AI trading risky?

Yes. Franklin layers hard guardrails — paper trades are capped at $400 per position and $900 total exposure, every real-money trade needs an approved `TradePlan` (approvals expire after 15 minutes), Polymarket orders are capped at $25 by default, and `--max-spend` caps a session — but all trading carries risk. Only trade what you can afford to lose.

### Can I override the risk limits?

The paper-trading caps and the trade-plan gate live in code, not in a prompt, and cannot be switched off — asking Franklin to skip them does nothing. The Polymarket per-order cap is adjustable with `POLYMARKET_MAX_BET_USD`, and your own `PreSpend` hooks can veto any money-moving tool. See [Risk Management](../products/trading/risk-management.md).

### What can Franklin trade?

Paper positions at live prices across crypto, FX and commodities; real bets on Polymarket (Polygon, your own funds); and read-only DEX quotes on Solana (Jupiter) and Base (0x). Live DEX swap execution is currently paused while Franklin adds complete local transaction validation.

### Does BlockRun charge trading fees?

No. Franklin's trading tools are free and open source. You pay only for the paid data they buy from the agent wallet (prediction-market data, on-chain RPC, web search — signals and crypto/FX/commodity prices are free), for model calls, and for Polymarket network fees.

### Is there a per-request fee?

Yes — a flat $0.001 transaction fee on every paid call, which covers on-chain settlement. There is no platform fee on top of the vendor's list price (for DeepSeek V4 Flash Vision and DeepSeek V4 Pro, DeepSeek's peak-hour rate; for DeepSeek V4.1 Flash, a BlockRun promotional price below DeepSeek's list).

## Technical

### Which AI models are available?

91 models including:
- OpenAI (GPT-6 Astra, GPT-6 Sol, GPT-6 Luna, GPT-5.6 Sol, GPT-5.5, GPT-5.4, GPT-5.4 Pro, GPT-5.2)
- Anthropic (Claude Fable 5.2, Fable 5.1, Opus 5.5, Opus 5, Opus 4.8, Sonnet 5.5, Sonnet 5, Sonnet 4.6, Haiku 4.5)
- Google (Gemini 3.1 Pro, Gemini 3.5 Flash)
- DeepSeek (DeepSeek Chat and DeepSeek Reasoner on V4.1 Flash, V4 Pro)
- Z.AI (GLM-5.2 with 1M context, GLM-5.1, GLM-5, GLM-5 Turbo)
- Moonshot (Kimi K3.1 Pro — 1M context, image + text input)
- MiniMax (MiniMax M3)
- Qwen (Qwen3.8 Max, Qwen3.7 Max — 1M context)
- xAI (Grok 4.7, Grok 4.6, Grok 4.5, Grok 4.3, Grok Build 0.1)
- Plus 9 free reasoning, coding, and vision models

Full list: [Models](../api-reference/models.md)

### Is the API OpenAI-compatible?

Yes. Use the same format as OpenAI's Chat Completions API.

### How do I use BlockRun with Claude Code?

```bash
claude mcp add blockrun -s user -- npx -y @blockrun/mcp@latest
```

Then call the `blockrun_wallet` tool with `action:"setup"` in Claude Code.

### What frameworks are supported?

- Claude Code, Cursor and any MCP client (blockrun-mcp; blockrun-claude-plugin for media spend gating)
- OpenClaw (ClawRouter, XClawRouter, lobster.cash skill)
- OpenAI Codex (clawrouter-codex bridge, blockrun-codex-plugin)
- NousResearch Hermes (ClawRouter-Hermes)
- DeepSeek Harness (dsh-clawrouter)
- OpenCode (@blockrun/opencode)
- LiteLLM (blockrun-litellm)
- Continue (native provider)
- ElizaOS (plugin)
- AgentKit and LangChain (via the Python SDK or the blockrun-litellm sidecar)
- GOAT SDK (via the TypeScript SDK; no official plugin yet)

Install commands for each are in the [Ecosystem](ecosystem.md).

### Can I get the provider's response verbatim?

Yes. `blockrun-llm-vip` (Python) and `blockrun-llm-go-vip` (Go) subclass the official Anthropic and OpenAI SDKs and only swap the transport, so thinking-block signatures, native `content[]`, cache-token usage and streaming events come back exactly as the provider sent them — no model substitution.

## Security

### Is my private key safe?

Your private key never leaves your machine. Only cryptographic signatures are sent.

### Where is my wallet stored?

`~/.blockrun/.session` (Base key) and `~/.blockrun/.solana-session` (Solana key) by default — shared by the MCP, the CLI, ClawRouter and the SDKs, so one wallet covers every tool.

### Can BlockRun steal my funds?

No. BlockRun can only claim the specific amount you authorize per request.

### Can I use my main wallet?

We recommend a dedicated wallet with small amounts. Don't use your main holdings wallet.

## Wallet Setup

### How do I create a wallet?

**Claude Code:**
```
blockrun_wallet action:"setup"
```

**Python:**
```python
from blockrun_llm import setup_agent_wallet
client = setup_agent_wallet()  # Creates a wallet if none exists
print(client.get_wallet_address())
```

### How much USDC do I need?

| Usage | Amount |
|-------|--------|
| Testing | $1-5 |
| Regular use | $5-20 |
| Heavy usage | $20-100 |

### Can I withdraw my funds?

Yes. Your wallet is a standard Ethereum (Base) or Solana wallet. Import the private key into any Web3 wallet to withdraw.

## Troubleshooting

### "MCP not found"

Restart Claude Code after installing:
```bash
pkill -f "claude"
claude
```

### "Wallet not found"

Run setup:
```
blockrun_wallet action:"setup"
```

### "Insufficient balance"

Check your balance and fund if needed:
```
blockrun_wallet
```

(or `blockrun status` with the CLI)

### "Network error"

Check internet connection and retry. If persistent, check [BlockRun status](https://blockrun.ai).

## Support

### How do I get help?

1. Check this FAQ
2. Read the [documentation](../README.md)
3. See [MCP Troubleshooting](../mcp/troubleshooting.md)
4. Open an issue on [GitHub](https://github.com/BlockRunAI)

### How do I report bugs?

Open an issue on the relevant GitHub repository:
- General / MCP: [blockrun-mcp](https://github.com/BlockRunAI/blockrun-mcp)
- Routing: [ClawRouter](https://github.com/BlockRunAI/ClawRouter)
- Franklin agent: [Franklin](https://github.com/BlockRunAI/Franklin)
- CLI: [blockrun-cli](https://github.com/BlockRunAI/blockrun-cli)
- Trading: built into [Franklin](https://github.com/BlockRunAI/Franklin) — see [Trading](../products/trading/overview.md)
- Python SDK: [blockrun-llm](https://github.com/blockrunai/blockrun-llm)
- TypeScript SDK: [blockrun-llm-ts](https://github.com/blockrunai/blockrun-llm-ts)
- Go SDK: [blockrun-llm-go](https://github.com/blockrunai/blockrun-llm-go)

### Where can I follow updates?

- [Twitter/X: @BlockRunAI](https://x.com/BlockRunAI)
- [GitHub: BlockRunAI](https://github.com/BlockRunAI)

## What's next?

::::cards

:::card{title="5-Minute Quickstart" href="../getting-started/quickstart.md" icon="Rocket"}
Fund a wallet and make your first paid call in under five minutes.
:::

:::card{title="Ecosystem" href="ecosystem.md" icon="Boxes"}
Products, SDKs, framework integrations, partners, and community projects.
:::

:::card{title="MCP Troubleshooting" href="../mcp/troubleshooting.md" icon="Terminal"}
Fixes for the most common Claude Code / MCP setup issues.
:::

::::
