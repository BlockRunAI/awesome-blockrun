---
title: ClawRouter
description: Open-source LLM router for OpenClaw. Drops every model that can't serve a request, decides locally in about 0.05 ms, and says why. No API keys.
---

# ClawRouter

**Fails closed. Decides locally in about 0.05 ms. Same request, same model. The reason comes with every pick.**

ClawRouter is an open-source LLM router for OpenClaw. Hard requirements remove every model that can't serve a request before anything is ranked, and the pick comes with its reason. One wallet, 92 models, zero API keys.

:::tip{title="In a hurry?"}
Install, fund a wallet, then run `/model blockrun/auto` in any OpenClaw conversation — that's it. Current release: **v0.12.314** (November 12, 2026).
:::

## Overview

ClawRouter classifies your prompt into a tier and a task type, then ranks the models that can serve it. Where each tier starts on each profile:

- **Simple questions** → Cheap models (Gemini 2.5 Flash on `auto`; a free model on `eco`)
- **Medium complexity** → Balanced models (Gemini 3.5 Flash on `auto`; GLM-5.3 Flash on `eco`)
- **Complex reasoning** → Premium models (Gemini 3.1 Pro on `auto`; Claude Fable 5 on `premium`)
- **Math, logic, proofs** → Reasoning models (DeepSeek Reasoner on `auto` and `eco`; Claude Sonnet 5 on `premium`)
- **Turns that need their tools** → Agent-tuned models (GPT-5 Mini, Claude Sonnet 5) — selected automatically in any profile

### What we claim, and what we don't

Four properties of [router-core](https://github.com/BlockRunAI/router-core), the engine ClawRouter runs. Each one is in code or CI, so you can check it:

| Property | What it means | Check it |
|---|---|---|
| **Fails closed** | Tools, vision, context window, output length and structured output are filtered before any scoring. If no model qualifies, the decision shows it instead of inventing a substitute. | router-core, stage 2 (hard eligibility) |
| **Sub-millisecond** | No model call and no network call to decide. About 0.05 ms per warm decision, p99 0.14 ms; the first decision in a process takes about 37 ms. | `node scripts/bench-route.mjs` in router-core |
| **Deterministic** | Same request and same config, same model — in every BlockRun product that routes and in both SDK languages. | the 88-request decision snapshot that fails router-core's CI when a pick moves |
| **Reason attached** | Every decision carries its tier, task type, confidence, ranked candidates and a plain-text reason. | `x-clawrouter-*` response headers; `routing.reasoning` in the SDKs |

What we don't claim: that it picks better models than you would, or that it saves a fixed percentage. Our own agent checkpoint found a quality gain whose 95% interval crosses zero. The number we publish is cost per successful task, on [CostToSolve](https://github.com/BlockRunAI/CostToSolve), a benchmark you can rerun. See [Routing Benchmarks](./benchmarks.md).

## Quick Start

### Installation (2 minutes)

```bash
# 1. Install ClawRouter (registers the plugin, syncs the model list, writes the auth profile, sets up a wallet)
curl -fsSL https://blockrun.ai/ClawRouter-update | bash

# 2. Fund wallet with USDC on Solana or Base ($5 is enough for thousands of requests) — optional, skip for the free tier

# 3. Restart OpenClaw
openclaw gateway restart
```

Prefer plain npm? Install the package, then **run `clawrouter setup`** — a bare `npm install -g` only puts the package on disk and leaves OpenClaw unregistered:

```bash
npm install -g @blockrun/clawrouter
clawrouter setup            # finishes OpenClaw integration — REQUIRED
openclaw gateway restart
```

New installs default to the **Solana** payment chain; existing installs stay on **Base**, where their USDC already lives. Switch any time with `/wallet solana` or `/wallet base`.

### Enable Smart Routing

In any OpenClaw conversation:

```
/model blockrun/auto
```

ClawRouter now picks a model for each request, and every decision carries its reason (see [View Routing Decision](#view-routing-decision)).

### Standalone (no OpenClaw)

ClawRouter also runs as a local OpenAI-compatible proxy on port 8402 for continue.dev, Cursor, VS Code, ElizaOS, or any OpenAI SDK:

```bash
npx @blockrun/clawrouter
```

Then point your client at `http://localhost:8402` with model `blockrun/auto` and any API key (e.g. `x402`). For continue.dev, `apiBase` must end with `/v1/`.

```python
from openai import OpenAI
client = OpenAI(base_url="http://localhost:8402", api_key="x402")
response = client.chat.completions.create(model="blockrun/auto", messages=[...])
```

## How It Works

ClawRouter does **not** pick "the cheapest model that can handle the prompt" — that framing was tested in v0.12.47 and reverted within 24 hours when fast/cheap models started giving shallow answers on hard tasks. The real architecture is **constraint-first**: hard requirements decide which models may compete, and a multi-objective ranker optimized across quality, cost, speed and reliability decides which one wins.

Since v0.12.242 the decision itself is made by [Router Core](https://github.com/BlockRunAI/router-core) (`@blockrun/router-core`, **V3.5**) — the routing engine extracted from ClawRouter and now shared by every BlockRun product (ClawRouter, Franklin, the `@blockrun/llm` SDKs, ClawRouter-Hermes). ClawRouter inlines it at build time, pinned to an exact commit, and injects its live model catalog at startup.

For the full technical deep-dive, see [Inside ClawRouter's Decision Layer](https://blockrun.ai/signal/clawrouter-quality-vs-cost-real-time-routing) and the [constraint-first router report](https://blockrun.ai/signal/router-v3-4-constraint-first-auto-routing). The summary:

### The Decision Pipeline (<1ms, fully local)

```
1. Classify  → 15-dimension lexical scorer → tier (SIMPLE / MEDIUM / COMPLEX / REASONING)
             → task classifier → shape (chat / extraction / code_edit / code_agent /
               tool_agent / tool_agent_parallel / debug / reasoning / reasoning_math /
               long_context / vision / …)
2. Filter    → hard constraints (tools · vision · context · max-output · structured output ·
               present in the live catalog) remove every model that cannot serve the request
3. Rank      → survivors scored on task quality × capability × cost × speed × reliability,
               with per-profile weights
4. Recover   → winner + the whole ranked list as an ordered fallback chain
```

No external API calls. No LLM inference in the classification step. Pure keyword matching and arithmetic — a warm decision costs about 0.05 ms (p99 0.14 ms); the first decision in a fresh process takes about 37 ms while the keyword matchers compile.

Steps 1 and 3 are the V3 portfolio layer: the tier says how much capability the request needs, the task type says what *kind* of work it is, and the portfolio ranks the eligible models against calibrated per-task evidence. The tier primary is a starting point, not the answer — a code-agent turn and a multiple-choice question in the same tier get different models.

### 15-Dimension Scoring

The classifier reads the prompt and scores it across 15 weighted dimensions:

| Dimension | Weight | Detects |
|---|---|---|
| reasoningMarkers | 0.18 | "prove", "theorem", "step by step" |
| codePresence | 0.15 | "function", "class", "import", backticks |
| multiStepPatterns | 0.12 | "first…then", numbered lists, "step N" |
| technicalTerms | 0.10 | "algorithm", "kubernetes", "distributed" |
| tokenCount | 0.08 | <50 tokens vs >500 tokens |
| creativeMarkers | 0.05 | "story", "poem", "brainstorm" |
| questionComplexity | 0.05 | >3 question marks |
| agenticTask | 0.04 | "edit", "deploy", "fix", "debug" |
| constraintCount | 0.04 | "at most", "within", "O()" |
| imperativeVerbs | 0.03 | "build", "create", "implement" |
| outputFormat | 0.03 | "json", "yaml", "table", "csv" |
| simpleIndicators | 0.02 | "what is", "hello", "define" |
| referenceComplexity | 0.02 | "the code above", "the API docs" |
| domainSpecificity | 0.02 | "quantum", "FPGA", "genomics" |
| negationComplexity | 0.01 | "don't", "avoid", "except", "without" |

**Multilingual:** Every keyword list ships in 9 languages (EN, ZH, JA, RU, DE, ES, PT, KO, AR). "证明这个定理" triggers the same reasoning classification as "prove this theorem."

### Tier Mapping

The weighted score lands on a single axis with three boundaries:

```
SIMPLE  <  0.0  <  MEDIUM  <  0.3  <  COMPLEX  <  0.5  <  REASONING
```

We classify the *request*, not the model. Tier first, model second. Two overrides apply on top of the scorer: conversations above 100K tokens are forced to COMPLEX, and structured-output requests (JSON/YAML) are lifted to at least MEDIUM.

### Sigmoid Confidence Calibration

When a score lands near a tier boundary, we don't trust it. The router runs:

```
confidence = 1 / (1 + exp(-12 × distance_from_boundary))
```

If confidence drops below 0.7, the request is reclassified as AMBIGUOUS and **defaults to MEDIUM, never SIMPLE.** The router fails upward, never downward — under uncertainty we'd rather spend a bit more than ship a bad result.

### Quality-First Fallback Chains

Each tier × profile combination resolves to a primary model plus an ordered fallback chain. Fallback ordering is the most important property of the system — the primary handles the happy path, the fallback handles reality (rate limits, outages, payment failures).

We descend by **quality first**, then trade quality for speed. Example COMPLEX-tier fallback under `auto`:

```
google/gemini-3.1-pro           ← primary
google/gemini-3.6-flash
google/gemini-3.5-flash
anthropic/claude-sonnet-5
xai/grok-4.5
google/gemini-2.5-pro
anthropic/claude-sonnet-4.6
openai/gpt-5.6-terra
openai/gpt-5.5
openai/gpt-5.4
zai/glm-5.3
moonshot/kimi-k3
deepseek/deepseek-v4-pro
deepseek/deepseek-chat
google/gemini-2.5-flash         ← last resort
```

The chain ends on cheap, fast models, so an outage across the flagships still gets an answer.

Full chains for every profile, plus the per-profile ranking weights, live in the repo's [routing-profiles.md](https://github.com/BlockRunAI/ClawRouter/blob/main/docs/routing-profiles.md).

### Runtime Capability Filtering

Before any model is scored, the candidate set is filtered against six hard constraints:

1. **Context window fit** — must hold (input + estimated output) × 1.10 safety buffer, measured against the *whole* conversation, not the last message
2. **Output length** — must be able to emit the requested `max_tokens`
3. **Tool calling** — if the turn actually needs its tools, only function-calling models stay (`tool_choice: "none"` is authoritative; host tool *descriptions* alone do not trigger it)
4. **Vision** — if request includes images, only vision-capable models stay
5. **Structured output** — an incompatible JSON/structured-output path disqualifies the model
6. **Catalog presence** — a model absent from the live catalog, or one the proxy has observed dead at the gateway (400/404/410), is removed from every chain before selection

A "cheaper" model lacking a required capability is removed from the candidate set, **never silently substituted.** This prevents the classic multi-step failure mode where a tool-call step gets routed to a model that can't actually call tools.

### Per-Request x402 Isolation

Every request is its own settled x402 transaction. There is no session state to corrupt. A provider failure on step 7 of a 20-step workflow doesn't cascade — the proxy walks the fallback chain in isolation for that single request, settles the call, and the workflow continues. Stale-session-state failure modes don't exist for ClawRouter, because we don't have sessions.

### 4-Tier Model Selection

Curated primaries per tier and profile (prices are input/output $/M tokens from `GET /api/v1/models`):

| Tier | ECO Model | AUTO Model | PREMIUM Model | AGENTIC Model ‡ |
|---|---|---|---|---|
| **SIMPLE** | nemotron-3.5-lightning (**FREE**) | gemini-2.5-flash ($0.30/$2.50) | gemini-3.5-flash ($1.50/$9.00) | gpt-4o-mini ($0.15/$0.60) |
| **MEDIUM** | glm-5.3-flash ($0.15/$0.50) | gemini-3.5-flash ($1.50/$9.00) | gpt-5.3-codex ($1.75/$14.00) | gpt-5-mini ($0.25/$2.00) |
| **COMPLEX** | glm-5.3-flash ($0.15/$0.50) | gemini-3.1-pro ($2/$12) | claude-fable-5 ($10/$50) | claude-sonnet-5 ($2/$10) |
| **REASONING** | deepseek-reasoner ($0.093/$0.186) | deepseek-reasoner ($0.093/$0.186) | claude-sonnet-5 ($2/$10) | claude-sonnet-5 ($2/$10) |

Every primary in this table is listed on `GET /api/v1/models`.
‡ Not a profile you pick — auto-selected in any profile when the turn actually needs its attached tools; prefers models that keep going instead of stopping to ask. Force or disable with `routing.overrides.agenticMode`.

The primary is where the tier starts, not where the request necessarily lands: the portfolio ranks every capability-eligible candidate for the detected task, so a tool-calling turn and a proof in the same tier resolve to different models. `/model free` is an alias rather than a routed profile: it pins the free default (`free/nemotron-3.5-lightning`, the same model that opens ECO SIMPLE) and walks the other free models as fallbacks, for $0 routing.

### Measured, with limits

V3.5, which ClawRouter ships today, is a catalog refresh of V3.4 on the same scorer and weights. Two experiments stand behind the policy, and neither says it picks better than you would:

- **V3.4 release gate** (2026-07-22, artifact `benchmark-router-v3.4-locale-guard-2026-07-22`): a 62-task fixture corpus, 186 paired outcomes against the previous policy. Task success +3.23 points, 95% interval +0.54 to +6.45. A fixture-corpus result, not a production claim.
- **Three-arm agent checkpoint** (`EVO-B5E8-3ARM-300-001`, closed 2026-08-05): τ-bench, BrowseComp and Terminal-Bench, three arms per task — the previous rules router, this router and a pinned flagship. Verified task success 49% for the previous router and 57% for this one, but the paired 95% interval on that gain is −1.9 to +15.5 points and crosses zero. It trails the flagship by 10 points, and the scorecard records `releaseEligible: false`.

The public benchmark you can rerun is [CostToSolve](https://github.com/BlockRunAI/CostToSolve), scored as cost per successful task. See [Routing Benchmarks](./benchmarks.md).

Two levers exist if you disagree with the new policy: `routing.strategy: "rules"` restores the V2 primary-first selector, and `routing.shadow` compares both strategies locally on a sample of requests without a second paid call.

## Smart Routing Examples

Real decisions from Router Core's bundled defaults on `auto` against the live catalog (prices are output $/M from `GET /api/v1/models`):

| Prompt | Tier / task | Routed To | Output $/M |
|--------|-------------|-----------|------------|
| "What is the capital of France?" | SIMPLE / chat | google/gemini-2.5-flash | $2.50 |
| "Prove that the sum of two odd integers is even, step by step." | REASONING / reasoning | deepseek/deepseek-v4-pro | $3.96 |
| "Cancel order B-42 and book the 9am flight to SFO." (tools attached) | AGENTIC / tool_agent_parallel | anthropic/claude-opus-4.8 | $25.00 |

Note the second row: the REASONING primary is DeepSeek Reasoner, but the portfolio ranked DeepSeek V4 Pro higher for this task shape. The tier primary is a starting point. Add `/model eco` and the SIMPLE row becomes a free model at $0.

## Features

### 100% Local Routing

- 15-dimension weighted scoring runs on your machine in <1ms
- No external API calls for routing decisions
- The routing decision runs locally: your prompt is not sent anywhere to choose a model
- The request itself then goes to the BlockRun gateway that serves the chosen model. blockrun.ai (Base) stores request and response content; sol.blockrun.ai (Solana) stores none. Free models run on third-party free tiers whose terms may let the host use prompts, so don't send sensitive data to a free model

### 92 Models

Access all major providers through one wallet:

- **OpenAI**: GPT-6 (Astra, Sol, Luna), GPT-6.1 Sol, GPT-5.6 (Terra, Luna, Sol, and their Pro modes), GPT-5.5, GPT-5.5 Pro, GPT-5.4, GPT-5.4 Pro, GPT-5.3 Codex, GPT-5.2, GPT-5.2 Pro, GPT-4.1, GPT-4o, o3, o4-mini
- **Anthropic**: Claude Fable 5.2, Fable 5.1, Fable 5, Opus 5.5, Opus 5, Opus 4.8, Sonnet 5.5, Sonnet 5, Sonnet 4.6, Haiku 4.5
- **Google**: Gemini 4 Argon, Gemini 4 Carbon, Gemini 3.1 Pro, Gemini 3.8 Flash, Gemini 3.6 Flash, Gemini 3.5 Flash, Gemini 3.5 Flash Lite, Gemini 2.5 Pro, Gemini 2.5 Flash
- **DeepSeek**: DeepSeek V4 Pro, DeepSeek V4.1 Flash (also as DeepSeek Chat / Reasoner)
- **xAI**: Grok 4.7, Grok 4.6, Grok 4.5, Grok 4.3, Grok Build 0.1
- **Z.AI**: GLM-5.3 (flagship, 1M context), GLM-5.3 Flash, GLM-5.2, GLM-5.1, GLM-5, GLM-5 Turbo
- **Moonshot**: Kimi K3.1 Pro (flagship, 1M context)
- **Qwen**: Qwen3.8 Max, Qwen3.8 Flash, Qwen3.7 Max, Qwen3.7 Plus, Qwen3.7 Flash
- **MiniMax**: MiniMax M3, MiniMax M2.7
- **Tencent / Xiaomi**: Hy4 Preview, MiMo-V2.5, MiMo-V2.5 Pro
- **Free tier (all FREE)**: free chat, reasoning and vision models with no per-token charge

[View all models →](../intelligence/pricing.md)

### x402 Micropayments

- Pay per request with USDC on Solana or Base — both wallets derive from one BIP-39 mnemonic
- Non-custodial - you control your wallet
- No API keys needed
- No subscriptions or prepaid credits

### Open Source

- MIT licensed
- Fully inspectable routing logic — the engine is its own repo, [router-core](https://github.com/BlockRunAI/router-core), pinned by commit
- No black boxes
- [View on GitHub →](https://github.com/BlockRunAI/ClawRouter)

## Usage

### Basic Usage

Once installed and enabled with `/model blockrun/auto`, ClawRouter works automatically:

```
You: Explain quantum computing in simple terms

ClawRouter: [Routes to google/gemini-2.5-flash - MEDIUM tier]
Response: Quantum computing uses quantum mechanics...
```

### Manual Model Selection

You can still override routing for specific requests:

```
/model openai/gpt-5.5
```

Shortcuts also work: `/model grok`, `/model br-sonnet`, `/model gpt5`, `/model o3`, `/model free`.

### Slash Commands

```
/wallet                 # Balance and address (both chains)
/wallet export          # Export mnemonic + keys for backup
/wallet recover         # Restore wallet from mnemonic on a new machine
/wallet solana          # Switch to Solana USDC payments
/wallet base            # Switch to Base (EVM) USDC payments
/wallet arc             # Switch to Arc (EVM) USDC payments — same address as Base
/stats                  # View usage and spend
/exclude add <model>    # Block a model from routing (aliases work: "grok-4", "free")
/exclude remove <model> # Unblock a model
```

Exclusions persist across restarts (`~/.openclaw/blockrun/exclude-models.json`). If every model in a tier is excluded, the safety net ignores the filter so routing never breaks.

### View Routing Decision

OpenClaw's log shows the tier, the model and the cost of every request:

```bash
openclaw logs --follow
```

```
[plugins] [SIMPLE] google/gemini-2.5-flash $0.0012 (saved 99%)
[plugins] [MEDIUM] deepseek/deepseek-chat $0.0003 (saved 99%)
[plugins] [REASONING] deepseek/deepseek-reasoner $0.0005 (saved 99%)
```

`saved` compares that call's price with the same call on Claude Opus. It is arithmetic on list prices, not a measure of the answer.

Non-streaming responses also carry `x-clawrouter-profile`, `x-clawrouter-tier`, `x-clawrouter-model`, `x-clawrouter-confidence` and `x-clawrouter-reasoning` headers (set `CLAWROUTER_DEBUG_HEADERS=off` to suppress them).

## Beyond Chat

The same wallet pays for the rest of the gateway through the proxy. Live per-model media prices are on [blockrun.ai/pricing](https://blockrun.ai/pricing):

- **Image generation** — `/cr-imagegen a dog dancing on the beach` (`--model`, `--size`). Every gateway image model, from CogView-4 up to GPT Image 2.5 and Nano Banana Pro at 4K; default `gpt-image`.
- **Image editing** — `/img2img --image ~/photo.png change the background to a starry sky`, with optional `--mask`.
- **Video generation** — `/videogen a red apple slowly spinning` (`--model`, `--duration`), or `POST /v1/videos/generations`. Seedance 1.5 Pro / 2.0 Mini / 2.0 Fast / 2.0 / 2.5 and Grok Imagine Video / Video 1.5; the MP4 is downloaded to local disk so it survives the upstream's temporary bucket.
- **Phone and voice** — `/cr-call +14155552671 "Confirm tomorrow's 3pm meeting"` places a real outbound AI voice call ($0.54 flat, up to 30 minutes); `clawrouter phone lookup|fraud|numbers ...` handles carrier lookup ($0.01), fraud signals ($0.05) and 30-day number leases ($5).

## Why ClawRouter?

### vs. OpenRouter / LiteLLM

|  | OpenRouter / LiteLLM | ClawRouter |
|--|---------------------|------------|
| **Setup** | Human creates account | Agent generates wallet |
| **Auth** | API key (shared secret) | Wallet signature (cryptographic) |
| **Payment** | Prepaid balance (custodial) | Per-request (non-custodial) |
| **Routing** | Proprietary / closed | Open source, client-side |
| **Agent-friendly** | No - needs human setup | Yes - agents can self-provision |

**ClawRouter is built for AI agents**, not developers.

- No account creation needed
- No API keys to manage
- Agents can fund their own wallets
- Cryptographic authentication (no shared secrets)

## Cost

Every call is priced before it runs and paid per request from the wallet; `/stats` shows what you spent. We don't publish a routing saving: whether a smaller model holds up depends on your work. The number we publish is cost per successful task, on [CostToSolve](https://github.com/BlockRunAI/CostToSolve).

## Supported Models

ClawRouter has access to all models available through BlockRun Intelligence:

### Chat Models

- **OpenAI**: GPT-6 Astra / Sol / Luna, GPT-6.1 Sol, GPT-5.6 Terra / Luna / Sol (+ Pro), GPT-5.5, GPT-5.5 Pro, GPT-5.4, GPT-5.4 Pro, GPT-5.3 Codex, GPT-5.2, GPT-5.2 Pro, GPT-4.1, GPT-4o, o1, o3, o4-mini
- **Anthropic Claude**: Fable 5.2, Fable 5.1, Fable 5, Opus 5.5, Opus 5, Opus 4.8, Sonnet 5.5, Sonnet 5, Sonnet 4.6, Haiku 4.5
- **Google Gemini**: 4 Argon, 4 Carbon, 3.1 Pro, 3.8 Flash, 3.6 Flash, 3.5 Flash, 3.5 Flash Lite, 2.5 Pro, 2.5 Flash, 2.5 Flash Lite
- **DeepSeek**: V4 Pro, V4.1 Flash (also as Chat / Reasoner)
- **xAI Grok**: Grok 4.7, Grok 4.6, Grok 4.5, Grok 4.3, Grok Build 0.1
- **Z.AI**: GLM-5.3 (1M context), GLM-5.3 Flash, GLM-5.2, GLM-5.1, GLM-5, GLM-5 Turbo
- **Moonshot**: Kimi K3.1 Pro flagship (1M context)
- **Qwen**: Qwen3.8 Max, Qwen3.8 Flash, Qwen3.7 Max, Plus, Flash
- **MiniMax**: MiniMax M3, M2.7
- **Tencent / Xiaomi**: Hy4 Preview, MiMo-V2.5, MiMo-V2.5 Pro
- **Free tier**: 9 models, no per-token charge

### Image Generation

- GPT Image 2 / GPT Image 2.5 Flare / GPT Image 2.5 Sunburst
- Nano Banana / Nano Banana 2 / Nano Banana 2 Lite / Nano Banana 2.1 / Nano Banana Pro
- Seedream 5
- Grok Imagine / Grok Imagine 2.0 / Grok Imagine Pro
- CogView-4

[View full pricing →](../intelligence/pricing.md)

## SDK Integration

Use ClawRouter's smart routing directly in your code with the `smart_chat()` method. The SDKs run the same Router Core engine — the Python SDK carries a line-by-line port, pinned to the same upstream commit, so an identical request routes identically in both languages:

::::tabs

:::tab{label="Python"}
```python
from blockrun_llm import LLMClient

client = LLMClient()

# Let Router Core pick, and read why
result = client.smart_chat("What is the capital of France?")
print(result.response)          # "Paris"
print(result.model)             # "google/gemini-2.5-flash"
print(result.routing.tier)      # "SIMPLE"
print(result.routing.reasoning) # why this model was picked

# Use routing profiles
result = client.smart_chat("Complex reasoning task...", routing_profile="premium")
```

[Python SDK Documentation](../../sdks/python.md#smart-routing-router-core)
:::

:::tab{label="TypeScript"}
```typescript
import { LLMClient } from '@blockrun/llm';

const client = new LLMClient({ privateKey: '0x...' });

// Let Router Core pick, and read why
const result = await client.smartChat('What is the capital of France?');
console.log(result.response);          // "Paris"
console.log(result.model);             // "google/gemini-2.5-flash"
console.log(result.routing.tier);      // "SIMPLE"
console.log(result.routing.reasoning); // why this model was picked

// Use routing profiles
const result2 = await client.smartChat('Complex reasoning task...', {
  routingProfile: 'premium'
});
```

[TypeScript SDK Documentation](../../sdks/typescript.md#smart-routing-router-core-v3)
:::

::::

### Routing Profiles

All SDKs support the same routing profiles:

| Profile | Behavior | Best For |
|---------|----------|----------|
| `eco` | Weights cost highest — opens on the free tier | Bulk processing |
| `auto` | Balances quality and cost (default) | Production workloads |
| `premium` | Always uses top-tier models | Critical tasks |

## Other Harnesses

- **OpenClaw** — the plugin above (slash commands, usage reports, image/video/voice commands).
- **Any OpenAI-compatible client** — continue.dev, Cursor, VS Code extensions, ElizaOS, custom agents — via the standalone proxy on `http://localhost:8402`.
- **NousResearch Hermes** — [ClawRouter-Hermes](https://github.com/BlockRunAI/ClawRouter-Hermes) (`pip install hermes-plugin-clawrouter`) supervises a local ClawRouter proxy for `hermes-agent`; same wallet, same routing engine.
- **Claude Code** — use [BRCC](https://github.com/BlockRunAI/brcc), which is purpose-built for Claude Code with the same smart routing and x402 payments.
- **OKX Agentic Wallet** — [XClawRouter](https://github.com/BlockRunAI/XClawRouter) is the same router with the wallet held in OKX's TEE instead of a local key: `curl -fsSL https://blockrun.ai/XClawRouter-update | bash`, then `npx @blockrun/xclawrouter setup` for an email + OTP login. No local private key is stored.

## Configuration

### Environment Variables

For basic usage, no configuration is needed. For advanced options:

| Variable | Default | Description |
|---|---|---|
| `BLOCKRUN_API_KEY` | unset | A `brk_live_…` key from [user.blockrun.ai](https://user.blockrun.ai); when set, ClawRouter pays from account credit via `api.blockrun.ai` instead of the wallet (`clawrouter login` / `clawrouter logout`) |
| `BLOCKRUN_WALLET_KEY` | auto-generated | Your wallet private key (a saved `~/.openclaw/blockrun/wallet.key` takes priority) |
| `BLOCKRUN_PROXY_PORT` | `8402` | Local proxy port |
| `CLAWROUTER_PAYMENT_CHAIN` | persisted selection | `solana` or `base`; overrides the saved payment chain |
| `CLAWROUTER_SOLANA_RPC_URL` | `https://api.mainnet-beta.solana.com` | Solana RPC endpoint for balance checks |
| `CLAWROUTER_DISABLED` | `false` | Disable smart routing (pass requests through as-is) |
| `CLAWROUTER_DEBUG_HEADERS` | `on` | Set to `off` to suppress `x-clawrouter-*` debug response headers |
| `CLAWROUTER_TOOL_CALL_PROSE` | `on` | Set to `off` to blank assistant prose on tool-calling turns (the pre-v0.12.248 behavior) |
| `BLOCKRUN_WEB_SEARCH` | auto-enabled | Set to `off` to skip registering BlockRun's Exa web search provider with OpenClaw |

### Advanced Settings

Routing overrides live in the plugin block of `~/.openclaw/openclaw.yaml` and are merged over Router Core's defaults — override just one tier without redefining the other three:

```yaml
plugins:
  - id: "@blockrun/clawrouter"
    config:
      maxCostPerRun: 0.50          # USD per session; default: no limit
      maxCostPerRunMode: graceful  # graceful = downgrade premium → auto → eco → free; strict = 429 at the cap
      routing:
        strategy: portfolio        # "rules" rolls back to the V2 primary-first selector
        # shadow: { strategy: rules, sampleRate: 0.1 }   # compare locally, no second paid call
        tiers:
          COMPLEX:
            primary: "anthropic/claude-sonnet-5"
            fallback: ["google/gemini-3.1-pro", "openai/gpt-5.6-terra"]
        # ecoTiers / premiumTiers / agenticTiers take the same shape; `agenticTiers: null` disables agentic switching
        classifier:
          confidenceThreshold: 0.7
        overrides:
          maxTokensForceComplex: 100000
          structuredOutputMinTier: MEDIUM
          ambiguousDefaultTier: MEDIUM
          # agenticMode: true | false   # force / disable the agentic tier set
```

Image generation bypasses `maxCostPerRun` — it is charged per x402 payment and not tracked per session. Full reference: [configuration.md](https://github.com/BlockRunAI/ClawRouter/blob/main/docs/configuration.md).

## Troubleshooting

### ClawRouter not routing

Run the checklist:

```bash
cat ~/.openclaw/extensions/blockrun-clawrouter/package.json | grep version   # should be 0.12+
curl http://localhost:8402/health                                   # proxy up, wallet, chain, balance
```

Then, in a conversation, `/wallet` for both addresses and the balance. If you installed with `npm install -g` and `/models` shows only OpenClaw's handful of defaults, run `clawrouter setup`.

For anything else, the doctor collects diagnostics and asks a model to analyze them:

```bash
npx @blockrun/clawrouter doctor                     # Claude Sonnet 4.6, ~$0.003
npx @blockrun/clawrouter doctor opus "why is my request failing?"   # Claude Opus 5, ~$0.01
```

### Wrong model selected

Watch the decision per request:

```bash
openclaw logs --follow
```

Then either pin a model (`/model <id>`), block one (`/exclude add <model>`), or override the tier's chain in `openclaw.yaml` (see above). `x-clawrouter-reasoning` on a non-streaming response explains the pick.

### High costs

Check what you spent and on what:

```
/stats
```

Set a session cap with `maxCostPerRun`, switch to `/model eco`, or `/exclude add gpt-5.4` to keep expensive models out of the chains.

### Updating

```bash
clawrouter update
openclaw gateway restart
```

`clawrouter update` refreshes both the OpenClaw-managed plugin and the global CLI, so they cannot drift apart.

## FAQ

### Do I need API keys?

No. ClawRouter uses x402 micropayments with USDC on Solana, Base or Arc. Just fund your wallet — or stay on the 9 free models with no wallet at all. Prefer a card? Sign up at [user.blockrun.ai](https://user.blockrun.ai) and run `clawrouter login brk_live_…`.

### How much should I fund my wallet?

$5 USDC is enough for thousands of requests. Average request costs $0.001-0.01.

### Can I use specific models?

Yes. Use `/model <model-id>` to override smart routing for specific requests.

### Is my data sent to BlockRun?

Routing decisions happen locally. The prompt itself is sent through the BlockRun gateway to the model you're routed to; nothing is sent anywhere to decide the route.

### Can I see the routing algorithm?

Yes. ClawRouter is [fully open source](https://github.com/BlockRunAI/ClawRouter) under MIT license, and the routing engine is its own MIT repo, [router-core](https://github.com/BlockRunAI/router-core).

### Does it work offline?

No. AI model access requires internet. But routing decisions are made locally.

## What's next?

::::cards

:::card{title="View all models" href="../intelligence/overview.md" icon="Brain"}
92 LLMs across OpenAI, Anthropic, Google, xAI, DeepSeek, Z.AI, Moonshot, MiniMax, and the free tier.
:::

:::card{title="Check pricing" href="../intelligence/pricing.md" icon="Zap"}
Per-token pricing, the free tier, and a what-$1-gets-you breakdown.
:::

:::card{title="Set up your wallet" href="../../getting-started/wallet-setup.md" icon="Wallet"}
Fund on Base or Solana and start routing in minutes.
:::

::::

## Support

- **GitHub Issues**: [Report a bug](https://github.com/BlockRunAI/ClawRouter/issues)
- **Telegram**: [Join community](https://t.me/blockrunAI)
- **Documentation**: [BlockRun Docs](https://blockrun.ai/docs)
