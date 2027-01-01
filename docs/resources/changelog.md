---
title: Changelog
description: All notable changes to BlockRun — gateway endpoints, model lineup, pricing, and SDK releases, newest first.
---

# Changelog

All notable changes to BlockRun, newest first — gateway endpoints, model lineup, pricing, and SDK releases.

## [2027-01-01]

### Removed — Grok Build 0.1, Tencent Hy4 Preview and Laguna S 2.1
- No provider serves these models any more, so calls to them failed. Nobody was charged for a failed call.
- **`xai/grok-build-0.1`** and the older **`xai/grok-code-fast-1`** are now answered by **`openai/gpt-5.6-luna`** at its price, $0.20/M in · $1.20/M out (they were $1.00/M · $2.00/M). Requests with `search_parameters` need a search model such as `xai/grok-4.3`.
- **`tencent/hy4-preview`** is now answered by **`minimax/minimax-m3`** at its price, $0.30/M · $1.20/M (it was $0.834/M · $2.501/M).
- **`poolside/laguna-s-2.1`** has no replacement at its price. Requests get a 400 before payment that names `deepseek/deepseek-v4.1-flash` ($0.093/M · $0.186/M).
- **`tencent/hy3`** still goes to `qwen/qwen3.7-flash` on `/v1/chat/completions`. `/v1/messages` now answers it with a 400 before payment.
- When a model's last provider disappears, the API now answers 503 `MODEL_UNAVAILABLE` and says to use another model, instead of a generic 500.
- Visible chat models are now **92**; total catalog **124**.

### Added — Gemini Helium
- **`google/gemini-helium`** ($1.50/M in · $7.50/M out, cached input $0.075/M, **1M context**, 65,536 max output, thinking, vision, tools) — Google's successor to Gemini 4 Hydrogen, at the same price. Thinking tokens count against `max_tokens`. Falls back to Gemini 4 Hydrogen.
- `/v1/chat/completions` also takes the spelling `google/gemini-4-helium` (and bare `gemini-4-helium`).
- Visible chat models are now **95**; total catalog **127**.

### Added — GLM-5.4
- **`zai/glm-5.4`** ($1.40/M in · $4.40/M out, cached input $0.26/M, **1M context**, 131,072 max output, image input, tools) — Z.AI's new flagship, and its first flagship with image input, at GLM-5.3's price.
- It always reasons. Its effort is `low`, `high` or `max`: `none` and `minimal` run as `low`, `medium` as `high`, `xhigh` as `max`. Reasoning tokens count against `max_tokens`.

### Added — Kimi K3.2 Flash
- **`moonshot/kimi-k3.2-flash`** ($0.30/M in · $1.20/M out, cached input $0.006/M, **1M context**, 131,072 max output, image + text input, tools, returns `reasoning_content`) — Moonshot's first Flash-tier Kimi, for high-volume and latency-sensitive work.
- It always reasons: `reasoning_effort: "none"` runs as `low`. Reasoning tokens count against `max_tokens`, so a very small `max_tokens` can return an empty answer.

### Changed — Gemini 3.8 Flash and 3.6 Flash move to Google's standard price
- **`google/gemini-3.8-flash`** and **`google/gemini-3.6-flash`** are now **$1.50/M in · $7.50/M out**, cached input $0.15/M, up from $0.75/M · $3.75/M (cached $0.075/M). Google's promotional rate for both ended on December 31, 2026, and we resell LLM tokens at cost.
- Two retired ids are answered by these models and priced the same way. `google/gemini-3.5-flash` goes to Gemini 3.6 Flash at $1.50/M · $7.50/M (it was listed at $1.50/M · $9.00/M). `google/gemini-2.5-pro` goes to Gemini 3.8 Flash at $1.50/M · $7.50/M (it was listed at $1.25/M · $10.00/M, so input is higher and output is lower).

## [2026-12-22]

### Added — Claude Opus 5.6 and Claude Sonnet 5.6
- **`anthropic/claude-opus-5.6`** ($4.00/M in · $20.00/M out, cache reads $0.20/M, **1M context**, 128K max output, vision) — Anthropic's newest Opus, at Opus 5.5's price. Anthropic retains requests to it for 30 days, so it is not on sol.blockrun.ai. Falls back to Opus 5.5.
- **`anthropic/claude-sonnet-5.6`** ($2.00/M · $10.00/M, cache reads $0.10/M, **1M context**, 128K max output, vision) — the newest Sonnet, at Sonnet 5.5's price. Falls back to Sonnet 5.5.
- Both always think, and thinking cannot be turned off; steer it with reasoning effort (`low`, `medium` default, `high`, `xhigh`, `max`). Sampling params are dropped, a forced tool choice is served as `auto`, and an assistant prefill is rejected (400, not charged).

### Changed — `reasoning_effort` reaches Claude
- On `/v1/chat/completions`, `reasoning_effort` now sets Claude's effort on every Claude model that has one. It was dropped on Bedrock, where Claude runs, so every call ran at the model's default. `none` and `minimal` map to `low`. Billing is unchanged: lower effort uses fewer tokens and costs less.
- Visible chat models are now **92**; total catalog **124**.

## [2026-12-15]

### Retired — Gemini 4 Argon
- **`google/gemini-4-argon`** — Google retired it on December 15, 2026 and now answers it with **`google/gemini-4-carbon`**, at Carbon's rates. The price is the same: **$4.00/M in · $20.00/M out**, cached input $0.20/M. Calls to it (and to bare `gemini-4-argon`) go to Gemini 4 Carbon, and the response names Carbon.
- Gemini 4 Carbon has the same 1M context and 65,536-token output limit. It thinks longer on hard tasks, so a call can use more output tokens. For faster answers, try `google/gemini-4-neon`.
- On api.blockrun.ai the old id keeps working, because Google itself answers it with Gemini 4 Carbon. It is no longer in the model list. Please switch to `google/gemini-4-carbon`.
- On blockrun.ai and sol.blockrun.ai, Gemini 4 Carbon now falls back to `google/gemini-4-neon` ($3.00/M · $15.00/M), only when the payment settles on actual usage. A call that prepaid an exact price returns an error instead of a cheaper model.
- Visible chat models are now **89**; total catalog **121**.

## [2026-12-13]

### Retired — Kimi K3.1 Pro Fast
- **`moonshot/kimi-k3.1-pro-fast`** is no longer offered. On blockrun.ai, sol.blockrun.ai and arc.blockrun.ai, calls to it (and to bare `kimi-k3.1-pro-fast`) now go to **`moonshot/kimi-k3.1-pro`**, the same model on Moonshot's standard endpoint, and are quoted and billed at its price: **$2.00/M in · $10.00/M out** instead of $4.00 / $20.00. Answers are slower.
- On api.blockrun.ai, which never swaps the model you name, a call to it returns 404 and is not charged. Use `moonshot/kimi-k3.1-pro`.
- Visible chat models are now **90**; total catalog **122**.

## [2026-12-11]

### Added — GPT-6.3 Astra
- **`openai/gpt-6.3-astra`** ($8.00/M in · $40.00/M out, cached input $0.40/M, **1M context**, 128K max output, vision, reasoning) — OpenAI's new flagship, released today at GPT-6.2 Astra's prices. Falls back to `gpt-6.2-astra`.
- Same request rules as GPT-6.2 Astra, measured on release day: the whole request reprices at $16.00/$60.00 once the prompt exceeds 272K tokens; a prompt cache is written by default and quoted at the $10.00/M write rate; `reasoning_effort` `max` is lowered to `xhigh` on plain chat, while tool calls run through OpenAI's Responses API at the effort you ask for; `service_tier: "flex"` is refused before payment.
- OpenAI's audio and video input for this model is not offered on the gateway yet.
- Visible chat models are now **91**; total catalog **123**.

### Retired — MiMo V2.5, MiMo V2.5 Pro
- **`xiaomi/mimo-v2.5`** and **`xiaomi/mimo-v2.5-pro`** — no provider serves them any more. On blockrun.ai, calls to them (and their bare names) now go to **`deepseek/deepseek-v4.1-flash`** on chat and messages, and are quoted and billed at its $0.093/M in · $0.186/M out instead of $0.14/$0.28 and $0.435/$0.87. It also has a 1M context and takes images. It runs in non-thinking mode, and its longest answer is 65,536 tokens instead of 131,072.
- Visible chat models are now **90**; total catalog **122**.

### Retired — o3, GPT-5 Mini
- **`openai/o3`** — OpenAI shut it down on December 11, 2026. Calls to it (and bare `o3`) now go to **`openai/gpt-5.4-mini`** on chat, messages and responses, like the rest of the o-series, and are quoted and billed at GPT-5.4 Mini's $0.75/M in · $4.50/M out instead of $2.00/$8.00.
- **`openai/gpt-5-mini`** — shut down the same day. Calls now go to **`openai/gpt-5.6-luna`** at $0.20/M in · $1.20/M out instead of $0.25/$2.00, with a 1M context window and image input.
- **`openai/gpt-5-nano`** — OpenAI shut it down the same day, but no current OpenAI model is as cheap, so it stays at its own $0.05/M in · $0.40/M out on chat completions until February 9, 2027, when it is retired. It no longer accepts `service_tier: "flex"`, and Base's `/v1/responses` no longer serves it. `openai/gpt-4.1-nano` keeps going to it.
- Visible chat models are now **92**; total catalog **123**.

---

## [2026-12-10]

### Added — Nano Banana 3
- **`google/nano-banana-3`** — Google's newest image model, for generation and image editing on blockrun.ai: $0.07 at 1024x1024 and $0.09 at 2048x2048, plus the $0.001 transaction fee. It thinks before it draws.
- Total catalog is now **124** models.

### Added — for API keys (`api.blockrun.ai`)
- **Every service is on the dashboard.** [Tools](https://user.blockrun.ai/dashboard/tools) now lists phone numbers, AI calls, Exa, prediction markets, DefiLlama, market prices, RPC, Modal, 0x, audio and video, with prices. The [Enterprise API](../getting-started/enterprise-api.md#services) page does too.
- **A credit limit for one key.** In **API Keys → Edit**, cap what a key may spend. A call it cannot cover returns `402 KEY_CREDIT_LIMIT_REACHED`.
- **Voice sessions (GPT Live).** Real-time voice over one WebSocket at `wss://live.blockrun.ai/v1/live/sessions`, $0.05 a minute. Turned on per account: ask support.

### Fixed — for API keys
- `GET /v1/images` returned links that did not open. They now use `https://api.blockrun.ai`.

---

## [2026-12-08]

### Changed — GPT-5.6 Sol back at OpenAI's list price, $5.00/$30.00
- **`openai/gpt-5.6-sol`** and **`openai/gpt-5.6-sol-pro`** now cost **$5.00/M in · $30.00/M out, $0.50/M cached, $6.25/M cache write** (was $4.00 / $20.00, $0.40 cached, $5.00 write). Above 272K prompt tokens the whole request is **$10.00/M in · $45.00/M out** (was $8.00 / $30.00).
- OpenAI's $4.00/$20.00 rate from 2026-08-21 was a promotion, and it has ended; OpenAI lists GPT-5.6 Sol at $5.00/$30.00 again. Per-token chat is billed at the vendor's list price, so ours follows it back up, on every BlockRun gateway. No other OpenAI model's price changes.

### Changed — Mistral Large 4 price follows Mistral's list down to $0.70/$2.10
- **`mistral/mistral-large-4`** is now **$0.70/M in · $2.10/M out, $0.07/M cached** (was $1.36 / $4.18, no cached rate). Mistral cut its list price and per-token chat is billed at the vendor's list price, so ours follows it down. On Base, Solana, Arc and api.blockrun.ai.
- **DeepSeek V4 Pro** and **DeepSeek V4 Flash Vision** keep their prices. Their per-token rates are DeepSeek's peak-hour list rate, charged at all hours; DeepSeek's own off-peak rate is half. The price pages now say so instead of only "the vendor's list price".

### Changed — DeepSeek V4.1 Flash price cut
- **`deepseek/deepseek-v4.1-flash`**, **`deepseek/deepseek-chat`** and **`deepseek/deepseek-reasoner`** now cost **$0.093/M in · $0.186/M out**, down from $0.14 / $0.28. Cached input is **$0.005/M**, down from $0.006. This is a promotional price with no end date announced yet.
- **`deepseek/deepseek-reasoner`** no longer falls back to `deepseek/deepseek-v4-pro`. If V4.1 Flash cannot be served, the call returns an error, the same as `deepseek-chat` and `deepseek-v4.1-flash`.

---

## [2026-12-06]

### Added — Kimi K3.1 Pro Fast
- **`moonshot/kimi-k3.1-pro-fast`** ($4.00/M in · $20.00/M out, $0.20/M cached, **1M context**, image + text input, returns `reasoning_content`) — the same Kimi K3.1 Pro on Moonshot's highspeed endpoint. In our test, 600 output tokens took 3 to 4 seconds against 24 on the standard endpoint.
- It only runs on the fast endpoint. If that endpoint is down, the call fails instead of being served slowly at the fast price. `moonshot/kimi-k3.1-pro` is unchanged at $2.00 / $10.00.
- Visible model counts go up by one. Visible chat models are now **94**; total catalog **125**.

## [2026-12-04]

### Added — Claude Haiku 5.5
- **`anthropic/claude-haiku-5.5`** — Anthropic's fastest Claude, at **$0.10 / $0.50 per 1M tokens** (cache read $0.01, write $0.125), a tenth of Haiku 4.5. 1M-token context, 128K output, vision and tools.
- A prompt over 100K tokens, cache reads and writes included, bills the whole request at $0.50 / $2.50.
- Adaptive thinking is on by default. `temperature`, `top_p` and `top_k` are dropped; an assistant prefill is refused (400, not charged).

### Removed — GPT Image 1
- OpenAI retired **`openai/gpt-image-1`**. A generation or edit that names it now answers `400` with `code: "model_retired"` before any payment, so nothing is charged, and suggests **`openai/gpt-image-2`**, which also supports mask inpainting.
- Image jobs submitted before the change still poll and deliver as before.
- Image models are now **15**.

### Added — two free models: Step 5 Preview and Inkling 2 Small
- **`stepfun/step-5-preview`** — StepFun's Step 5 Preview, free with no key and no wallet. Reasons, calls tools and reads images; first streamed token in about half a second on our pool. A preview: if NVIDIA renames or retires it, calls redirect rather than fail.
- **`thinkingmachines/inkling-2-small`** — Thinking Machines' Inkling 2 Small, free with no key and no wallet. Small and fast (about a second), reasoning, tool calling and image input.
- Both are hosted by NVIDIA, accept up to 1M `max_tokens` (32K output listed), and fall back to `nvidia/nemotron-3-super-120b`.
- Free models are now **9**; visible chat models **92**; total catalog **125**.

---

## [2026-12-03]

### Added — ElevenLabs Music
- **`elevenlabs/music-v2.5`** — studio-quality instrumentals and songs at exactly the `duration_seconds` you ask for (5 to 240), generated in a few seconds. **$0.0025 per second** + $0.001 fee per call: a 30-second track is $0.076.
- It writes and sings its own lyrics from the prompt; sending `lyrics` is refused before payment. A prompt ElevenLabs refuses answers `400 content_policy_violation` without a charge.
- `/api/v1/models` and `/api/v1/audio/models` list it with `billing_mode: "per_second"` and `pricing.per_second`.
- Music models are now **4**; total catalog **124**.

### Added — Google Lyria music
- **`google/lyria-3.5`** — Google DeepMind's flagship music model: full songs with vocals and lyrics, or instrumentals, up to a few minutes, usually generated in under a minute. **$0.08 per song** + $0.001 fee.
- **`google/lyria-3-clip`** — 30-second clips with vocals or instrumental, the cheapest music in the catalog. **$0.04 per clip** + $0.001 fee.
- Both run on `POST /api/v1/audio/generations` next to `minimax/music-2.5+`, which stays the default. Lyria returns the generated lyrics, and a prompt its content policy refuses answers `400 content_policy_violation` without a charge.
- Music models are now **3**; total catalog **123**.

---

## [2026-12-01]

### Retired — Gemini 2.5 Flash, Gemini 2.5 Pro
- **`google/gemini-2.5-flash`** — Google moved it to Gemini 3.5 Flash-Lite on December 1. Calls now go to **`google/gemini-3.5-flash-lite`** at the same $0.30/M in · $2.50/M out, on every API including the native Gemini one. Gemini 3.5 Flash-Lite is now listed with image input.
- **`google/gemini-2.5-pro`** — Google moved it to Gemini 3.8 Flash. Calls now go to **`google/gemini-3.8-flash`** at $0.75/M in · $3.75/M out instead of $1.25/$10.00, with no long-context surcharge.
- Visible chat models are now **91**; total catalog **119**.

### Changed — Gemini 4 Argon and Carbon price
- **`google/gemini-4-argon`** and **`google/gemini-4-carbon`** are now $4.00/M in · $20.00/M out, cached input $0.20/M, up from $2.00/M · $10.00/M (cached $0.10/M). Google's introductory rate for both ended on November 30, and we resell LLM tokens at Google's price, as announced when each model launched. Nothing else about either model changes.
- Gemini 4 Argon now falls back to **`google/gemini-4-neon`** ($3.00/M · $15.00/M) instead of Gemini 4 Hydrogen, and Gemini 3.1 Pro to **`openai/gpt-5.6-terra`** (the same $2.00/M · $12.00/M) instead of Gemini 4 Carbon, so a fallback stays within the price range of the model you asked for. Gemini 4 Carbon still falls back to Gemini 4 Argon.

---

## [2026-11-30]

### Changed — No platform fee on chat, no markup on media
- Chat calls no longer carry the 5% platform fee, and image, video, sound-effect and speech generation no longer carry the 5% markup, on Base and Solana. You pay the vendor's list price. Live Search stays a flat price per call.
- API-key accounts on [api.blockrun.ai](../getting-started/enterprise-api.md) drop the 5% media markup too: image, video, sound-effect and speech generation are billed at the vendor's list price, before any terms your account has agreed. Chat there never carried the platform fee.
- Per-token chat (`/v1/chat/completions`, `/v1/messages`, `/v1/responses`, `/v1beta`, and Solana batch) is billed at the vendor's list price. `chatPlatformFeePercent` on `/api/pricing` and `platform_fee_percent` on `/v1/models` are now 0.
- Image, video, speech and sound-effect prices drop by the 5% they used to carry: for example, Nano Banana is $0.051 per image including the fee (was $0.0535), and ElevenLabs Flash v2.5 is $0.05 per 1k characters (was $0.0525). Music stays $0.20 per track.
- Base's flat $0.001 per-call transaction fee is unchanged. Solana has no per-call fee, only its $0.001 minimum payment.

---

## [2026-11-28]

### Added — GPT-6.1 Terra
- **`openai/gpt-6.1-terra`** ($1.00/M in · $5.00/M out, cached input $0.05/M, 1M context, 128K max output, vision, tools) — OpenAI's cost-efficient GPT-6.1 model at half GPT-6.1 Sol's rate, with knowledge through June 2026. Prompts over 272K tokens bill the whole request at $2.00/M in · $7.50/M out, as OpenAI does. It serves [Flex](/docs/getting-started/enterprise-api#flex) at half the standard rate. It writes a prompt cache by default, which OpenAI bills at $1.25/M, so an `exact` quote prices input at that rate.
- Accepts `reasoning_effort` `none` (like GPT-6 Sol and Luna); `minimal` is raised to `low`, and `max` is lowered to `xhigh` on plain chat. Tool calls run through the Responses API at the effort you ask for.
- Visible chat models are now **93**; total catalog **121**.

---

## [2026-11-24]

### Retired — o1, o3-mini, o4-mini, Gemini 3.5 Flash, Cohere North Mini Code
- **`openai/o1`, `openai/o1-mini`, `openai/o3-mini`, `openai/o4-mini`** — OpenAI shut these down on October 23, 2026. Calls to them (and their bare names) now go to **`openai/gpt-5.4-mini`** on chat, messages and responses, and are quoted and billed at GPT-5.4 Mini's price ($0.75/M in · $4.50/M out). `openai/o3` is unaffected.
- **`google/gemini-3.5-flash`** — Google has served Gemini 3.6 Flash under this name since mid-October. Calls now go to **`google/gemini-3.6-flash`** on every API, at its $0.75/M in · $3.75/M out instead of $1.50/$9.00. Gemini 4 Argon now falls back to Gemini 4 Hydrogen, and Gemini 3.1 Pro to Gemini 4 Carbon.
- **`cohere/north-mini-code`** (free) — no longer served upstream. Calls redirect to **`poolside/laguna-xs-2.1`**, the other free coding model.
- Visible chat models are now **92**; total catalog **120**; free models **8**.

### Fixed — GPT Image 1 edits
- **`openai/gpt-image-1`** edits (`/v1/images/image2image`, `/v1/images/edits`) had been failing with a model-not-found error. They work again.

---

## [2026-11-19]

### Added — Gemini 4 Neon
- **`google/gemini-4-neon`** ($3.00/M in · $15.00/M out, cached input $0.15/M, 1M context, 65,536 max output, thinking, vision, tools) — Google's newest Gemini 4, released 2026-11-18, for agentic coding, knowledge work and long-context reasoning. No long-context tier and no announced price change. Multi-round tool calling works, with the thought signatures Gemini 4 requires handled by the gateway. Falls back to `google/gemini-3.1-pro` if its upstream fails and the caller allows fallback.
- Visible chat models are now **97**; total catalog **125**.

### Changed — Nano Banana Pro 1K and 2K price
- **`google/nano-banana-pro`** at 1024x1024 and 2048x2048 is now $0.17 per image ($0.1795 charged with margin and fee), up from $0.10. Google bills these sizes at about $0.134 an image. 4K stays $0.30 ($0.316 charged). Generation and editing alike.

---

## [2026-11-18]

### Changed — A 5% platform fee on pay-per-call chat
- Per-token chat paid per call on blockrun.ai and sol.blockrun.ai is billed at **the vendor's list price, plus a 5% platform fee**, then the flat **$0.001 per-request transaction fee** as before. The 402 quote includes it; `upto` and batch settlement apply it to the tokens produced. Example: `openai/gpt-5.5` with a one-word prompt and no `max_tokens` is quoted $0.259143 (was $0.246850).
- Published per-token rates do not change: `/api/pricing`, `/v1/models` and the price list stay at each vendor's list price. The fee is published beside them as `chatPlatformFeePercent` (`/api/pricing`) and `platform_fee_percent` (each `/v1/models` chat row); a cost estimator should multiply token cost by `1 + fee / 100`.
- No fee on free models, flat-priced rows, the Live Search surcharge, Decisions, `/v1/search`, media, or data and partner APIs. API-key accounts on [api.blockrun.ai](../getting-started/enterprise-api.md) are not affected.

### Added — Fast mode for GPT-6 Luna on api.blockrun.ai
- `openai/gpt-6-luna` with `service_tier: "fast"`, or the alias `openai/gpt-6-luna-fast`, runs in OpenAI's Fast mode on [api.blockrun.ai](../getting-started/enterprise-api.md#fast): up to 2.5x faster at twice the standard rate ($0.20/M in, $1.00/M out; $0.40/$1.50 past 272K). Billed at the standard rate when OpenAI serves it at standard speed. Not on other models, background Responses or an absolute agreed price (a percentage discount still applies), and not on blockrun.ai or sol.blockrun.ai.

---

## [2026-11-17]

### Added — GPT-6.2 Astra, GPT-6.2 Sol and Gemini 4 Hydrogen
- **`openai/gpt-6.2-astra`** ($8.00/M in · $40.00/M out, cached input $0.40/M, **1M context**, 128K max output, vision, reasoning) — OpenAI's most capable model, knowledge through May 2026. Its output rate is 20% below GPT-6 Astra's.
- **`openai/gpt-6.2-sol`** ($2.00/M in · $10.00/M out, cached input $0.10/M, 1M context, 128K max output, vision, reasoning) — OpenAI's everyday model, knowledge through June 2026. Falls back to `gpt-6.1-sol`, at the same rate, if its upstream fails.
- Both reprice the whole request at 2x input and cached rates, 1.5x output once the prompt exceeds 272K tokens, as OpenAI bills it ($16.00/$60.00 on Astra, $4.00/$15.00 on Sol).
- Both write a prompt cache by default, billed by OpenAI at 1.25x input. The `exact` quote prices input at that write rate ($10.00/M on Astra, $2.50/M on Sol); `upto` adds the premium only on tokens actually written.
- `reasoning_effort` takes `low`, `medium`, `high`, `xhigh` and `max`. On plain chat `max` is lowered to `xhigh`; tool calls run through OpenAI's Responses API at the effort you ask for, `max` included. `none` and `minimal` are raised to `low`.
- Refused before payment on both, and on `gpt-6.1-sol`: `service_tier: "flex"` (OpenAI does not offer Flex on these models). Refused on every model: `prompt_cache_options.ttl` other than `"30m"` (a 12-hour cache write bills 2.5x input).
- **`google/gemini-4-hydrogen`** ($1.50/M in · $7.50/M out, cached input $0.075/M, 1M context, 65,536 max output, thinking, vision, tools) — Google's fast, efficient Gemini 4 for everyday coding and agent work. No long-context tier and no announced price change. Multi-round tool calling works, with the thought signatures Gemini 4 requires handled by the gateway.
- Visible chat models are now **96**; total catalog **124**.

### Added — Gemini Decision 1 on Decisions
- **`gemini-decision-1`** by Google on [`POST /v1/decisions`](../api-reference/decisions.md) — up to 1,000 yes/no, choice and score questions about one input in a single call, each with a probability and a confidence. Text and images. $0.10 per million input tokens, nothing for output; pay per call on blockrun.ai and sol.blockrun.ai ($0.001 fee, at most $0.027215 a call), or from credit on api.blockrun.ai. `gpt-6-luna` stays the default.

---

## [2026-11-11]

### Changed — Seedance video has synced audio by default for every input
- `/v1/videos/generations` now defaults `generate_audio: true` on every Seedance call: text-to-video, image-to-video, first/last frame, reference images/video/audio and RealFace. Before, audio was on by default only for text-to-video.
- Pass `generate_audio: false` for a silent clip. An explicit value is always honored.
- The price is unchanged; audio was already included in the per-second rate.

---

## [2026-11-10]

### Added — Claude Fable 5.2; Decisions on x402
- **`anthropic/claude-fable-5.2`** ($8.00/M · $40.00/M, cached $0.20/M, **1M context**, 128K max output, vision) — Anthropic's most capable model, successor to Fable 5.1 at a lower price. Thinking is always on; a forced tool choice is served as `auto`; `speed: "fast"` is refused before payment. No fallback model. If it fails before you are charged, you get an error and pay nothing. A stream is charged when it starts producing output, and a non-streaming call on an `exact` quote once it has run 45 seconds; a failure after that returns 502 saying you were charged, so do not pay again. When the model is switched off, `/v1/chat/completions` and `/v1/messages` answer 503 with `code: "MODEL_UNAVAILABLE"` before payment. A refusal with no output is not charged when the input is 100K tokens or less, unless the call was already charged at 45 seconds. A request that writes a prompt cache is quoted with Anthropic's 1.25x cache-write rate on its input, on `exact` and on the `upto` ceiling; 1-hour cache writes are sent as 5-minute ones. Anthropic retains requests to this model for 30 days, so it is not available under zero data retention.
- **`POST /v1/decisions` on blockrun.ai** — OpenAI Decisions over x402: estimated input tokens × $0.10/M plus the $0.001 fee, quoted in the 402. The estimate counts every ASCII character as a token, so it never comes in under the real count. The keyed endpoint on api.blockrun.ai bills reported input tokens from credit.

### Changed — Decisions are paid from credit
- [`POST https://api.blockrun.ai/v1/decisions`](../api-reference/decisions.md) and `/v1/decide` are no longer free. You pay for input tokens at the `gpt-6-luna` input price ($0.10 per million), plus your account margin, from your credit.
- There is no hourly limit any more. Your balance is the limit. A prepaid account with no balance gets `402`.
- A timeout is charged the hold: the price of 64,000 input tokens, plus your margin. Errors from your request or from OpenAI are not charged. No refunds. See [Billing](../api-reference/decisions.md#billing-api-key-and-credit).

---

## [2026-11-04]

### Changed — Grok Imagine Pro generates at medium quality, at a new price
- xAI retired the model behind `xai/grok-imagine-image-pro` on 2026-11-02 and began serving its requests at the low quality of Grok Imagine 2.0. Pro now requests Grok Imagine 2.0 at medium quality, one tier above `xai/grok-imagine-image-2.0`.
- A 1024x1024 image is quoted at $0.064, up from $0.0535. The 402 quote always shows the current price before you pay.
- For the lower price, use `xai/grok-imagine-image-2.0` at $0.043 per image. The model id `xai/grok-imagine-image-pro` is unchanged.

## [2026-11-03]

### Changed — Pay-per-call chat is charged at your full max_tokens
- The 402 quotes input plus output at your `max_tokens`. An `exact` payment settles that quote, so set `max_tokens` to what you need. Pay with `upto` (Base) or batch settlement (Solana) and you are charged only the tokens produced.
- On blockrun.ai an `exact` chat payment used to be quoted at a share of `max_tokens` as output. It is now quoted, and settled, at the full `max_tokens`, the same as `exact` on sol.blockrun.ai. A request with no `max_tokens` is quoted at the default 8192 (or the model's maximum output, if lower). Example: `openai/gpt-5.5` with a one-word prompt and no `max_tokens` is now quoted $0.246850; with `"max_tokens": 1000` it is $0.031090.
- `upto` is offered on Base as a second `accepts` entry on the models that support it, currently the DeepSeek and Anthropic models. It authorizes the same ceiling and settles only the tokens produced. Select the entry by `scheme`, not by position.
- The GPT-6 reasoning-effort uplift from 2026-10-10 no longer changes a price: the quote is already the full ceiling.
- This applies to `/v1/chat/completions`, `/v1/messages` and `/v1/responses` (where the ceiling is `max_output_tokens`, and an unset one is the model's maximum output, not 8192). Metered API-key billing (user.blockrun.ai, api.blockrun.ai) bills actual usage and is unaffected. See [How the quote is computed](../api-reference/chat-completions.md#payment-required-402).

### Changed — Async media is released once its payment confirms
- On image generation, image editing, music and video, a finished job's result is now handed over only after its payment is confirmed on-chain. While the transfer confirms, the poll (or the POST, on the fast path) answers `202` with `payment_status: "settling"` and `Retry-After: 3`. Keep polling `poll_url` with the same wallet; no second charge is taken while a transfer is unresolved.
- A transfer that confirms under a different transaction hash, for example after the facilitator bumped its gas, is still recognised as paid.
- Cancelling the signed authorization while its transfer is pending counts as a failed payment: the result is not released.

### Changed — Errors never carry upstream text on a 429 or 5xx
- `debug` now appears only on a caller-fault `4xx`, redacted. Rate limits, upstream failures and gateway errors return just `code` and `message`. Quote the `x-blockrun-gateway-request-id` response header when you report one. See [Errors](../api-reference/errors.md).

### Added — Model-swap headers on streams, readable from browsers
- A paid stream that fails over to its fallback model now sends `X-Fallback-Used`, `X-Original-Model` and `X-Fallback-Model`, as non-streaming responses already did.
- Model-swap headers are listed in `Access-Control-Expose-Headers` whenever they are present.
- Swap headers and response bodies name public model ids. When the same model answers from another endpoint, it is no longer reported as a swap.

### Changed — Errors inside a stream carry a code, not upstream text
- A failure after a stream has started ends with a fixed message and a code: `deadline`, `stall`, `rate_limited` or `upstream_error`. An upstream rejection of one of your parameters still gives its redacted reason. See [Errors](../api-reference/errors.md#errors-after-a-stream-has-started).

### Fixed
- Unpaid requests with an empty or invalid body (discovery crawlers, uptime monitors) got a `500` from 2026-11-02 03:54 UTC to 2026-11-03 00:30 UTC instead of the `402` challenge. Paid calls were unaffected.
- `sol.blockrun.ai` now redirects `http://` to `https://` with a `301` and sends `Strict-Transport-Security`, matching blockrun.ai.
- `llms.txt` no longer lists the internal-only `/v1/zerox/trade-analytics/*` endpoints.
- Prediction-market paths with a template placeholder instead of an id (for example `REPLACE_WITH_MARKET_ID`, `TOKEN_ID`, `test`) now return `404` before any payment is requested, instead of being charged.

## [2026-10-25]

### Added — Kimi K3.1 Pro
- **`moonshot/kimi-k3.1-pro`** ($2.00/M in · $10.00/M out, $0.20/M cached, **1M context**, image + text input, returns `reasoning_content`) — Moonshot's post-trained successor to Kimi K3, built for long-horizon coding and agents. Cheaper than K3's $3.00/$15.00. Verified live with real completions, streaming, forced and automatic tool calls, and vision before listing.
- Kimi K3.1 Pro replaces K3 as the featured Kimi. `moonshot/kimi-k3` is hidden from the public list but stays routable.
- Visible model counts are unchanged.

## [2026-10-10]

### Changed — GPT-6 calls are priced by reasoning effort *(superseded 2026-11-03: `exact` chat is now quoted at the full `max_tokens`)*
- A pay-per-call chat request is charged before it runs: its input plus a tenth of its `max_tokens` as output. On GPT-6, higher `reasoning_effort` spends more reasoning, which bills as output; measured on GPT-6.1 Sol, `high` ran up to 2.3x the output of `medium`, `xhigh` up to 2.5x, `max` up to 4.4x.
- On every GPT-6 model the output share of the quote now scales with the effort requested: **2.5x at `high`, 3x at `xhigh`, 4.5x at `max`**, never past `max_tokens`. No effort, `low` and `medium` are charged exactly as before. On plain chat, where `max` is served as `xhigh`, it is charged as `xhigh`.
- This applies to `/v1/chat/completions` and `/v1/responses`. Metered API-key billing (user.blockrun.ai, api.blockrun.ai) bills actual usage and is unaffected.

## [2026-10-09]

### Changed — GPT-6 reasoning effort
- **`reasoning_effort: "max"` now works on every GPT-6 model.** It used to fail with a 400 on chat completions. On plain chat the gateway now lowers it to `xhigh`; on tool calls, which the gateway serves through OpenAI's Responses API, it is sent as `max`.
- **GPT-6 tool calls now run at the effort you ask for.** They used to run at `medium` whatever the request said, so a `low` call billed medium reasoning; now it bills low. With no `reasoning_effort`, tool calls still default to `medium`.
- `none` and `minimal` are raised to `low` on `gpt-6-astra` and `gpt-6.1-sol`. `gpt-6-sol` and `gpt-6-luna` accept `none`; `minimal` is raised to `low` on all four.

### Added — GPT-6.1 Sol
- **`openai/gpt-6.1-sol`** ($2.00/M in · $10.00/M out, **1M context**, 128K max output, vision, reasoning) — OpenAI's 2026-09-29 refresh of the GPT-6 Sol tier, knowledge cutoff 2026-04-30. Same price as `gpt-6-sol`, but cached input is **$0.10/M**, half of Sol's $0.20/M; cache writes are $2.50/M.
- Like the rest of GPT-6, it reprices the whole request at 2x input and cached rates, 1.5x output once the prompt exceeds 272K tokens — $4.00/$15.00 above the threshold — as OpenAI bills it.
- Tool calls work: the gateway routes them through OpenAI's Responses API, so no client change is needed. `reasoning_effort` accepts `low` through `max` (see the effort change above); `none` and `minimal` are raised to `low`. No Flex tier yet.
- Falls back to `gpt-6-sol`, at the same rate, if its upstream fails.
- Visible chat models are now **88**; total catalog **115**.

## [2026-10-07]

### Changed — Decisions replaces OpenJev; free with a key, on api.blockrun.ai only
- Typed judgments are now **OpenAI Decisions-compatible** (`gpt-6-luna`): `predicate`, `choice` and `score` questions over text or images. [`POST https://api.blockrun.ai/v1/decisions`](../api-reference/decisions.md), free for any registered key — register at [user.blockrun.ai](https://user.blockrun.ai) and create one. Any OpenAI SDK works with `base_url="https://api.blockrun.ai/v1"`.
- **Not sold over x402.** There is no Decisions route or price on `blockrun.ai`: the x402 minimum payment is above what a judgment costs.
- **OpenJev is retired.** `POST https://api.blockrun.ai/v1/decide` stays as a compatibility alias that translates the old shape; see [Decide (legacy)](../api-reference/decide.md).

### Added — Mistral Large 4
- **`mistral/mistral-large-4`** ($0.68/M in · $2.09/M out, **512K context**, 262K max output) — Mistral's flagship, released 2026-10-06. Reasoning, tool calling, JSON mode and image input. It reasons by default and the reasoning bills as output, so leave room in `max_tokens`.
- The price is Mistral's launch rate, half its $1.36 / $4.18 list. When Mistral ends the promotion the price here moves with it.
- Visible chat models are now **87**; total catalog **114**.

## [2026-10-02]

### Removed — Gemma 4 31B (free), the same day
- **`nvidia/gemma-4-31b`** is delisted. The free upstream stopped answering: no response inside 120 seconds, on short and realistic prompts alike. Calls now redirect to `nvidia/nemotron-3-super-120b`, and it comes back when the upstream does.
- Visible chat models are now **86**; total catalog **113**; free models **7**.

### Added — Qwen3.8 Max, Tencent Hy4 Preview, Laguna S 2.1, Muse Glimmer 30B, Gemma 4 31B on Base
- **`qwen/qwen3.8-max`** ($2.00/M in · $6.00/M out, **1M context**, 131K max output) — the newest Qwen flagship. Falls back to Qwen3.7 Max, which costs less, if its upstream fails.
- **`tencent/hy4-preview`** ($0.834/M · $2.501/M, **1M context**, 64K max output) — Tencent's 770B open-weight MoE. It reasons before answering; a small `max_tokens` can be spent entirely on reasoning.
- **`poolside/laguna-s-2.1`** ($0.09/M · $0.18/M, **1M context**, 131K max output) — Poolside's 118B open-weight coding model, the paid sibling of the free Laguna XS 2.1.
- **`nvidia/muse-glimmer-30b`** (free, 131K) — Meta's open 30B after Llama. Reasons first; ask for 1000+ `max_tokens`.
- **`nvidia/gemma-4-31b`** (free, 131K) — Google's Gemma 4.
- Solana (`sol.blockrun.ai`) has listed all five since 2026-09-07; Base (`blockrun.ai`) now matches. Each was verified with real completions on the upstream the gateway uses, and each paid price is the upstream's rate.
- Visible chat models are now **87**; total catalog **114**; free models **8**.

---

## [2026-09-29]

### Added — Claude Opus 5.5, Claude Sonnet 5.5, Grok 4.7
- **`anthropic/claude-opus-5.5`** ($4.00/M in · $20.00/M out, **1M context**, 128K max output, vision) — the newest Opus, and cheaper than Opus 5 ($5/$25). Cache reads are $0.20/M, 0.05x input rather than the usual 0.1x. Thinking is always on; set a low `output_config.effort` to keep it short.
- **`anthropic/claude-sonnet-5.5`** ($2.00/M · $10.00/M, **1M context**, 128K max output, vision) — the newest Sonnet at Sonnet 5's price. Falls back to Sonnet 5 at the same rate if its upstream fails.
- **`xai/grok-4.7`** ($2.00/M · $6.00/M, **500K context**, vision, reasoning effort `low`–`xhigh`) — xAI's newest flagship. Doubles to $4.00/$12.00 once a prompt reaches 200K tokens, as xAI bills it. Falls back to Grok 4.6 at the same rate.
- Opus 5.5 and Sonnet 5.5 reject a forced tool choice and a `{"type": "disabled"}` thinking block. The gateway serves a forced choice as `auto`, drops `disabled` on Opus 5.5 (it cannot turn thinking off), and translates it to Sonnet 5.5's own off switch, `between_tools`. Requests written for Opus 5 / Sonnet 5 work unchanged.
- All three were verified with real completions on the production upstreams before listing, available on both Base (`blockrun.ai`) and Solana (`sol.blockrun.ai`).
- Visible chat models are now **82**; total catalog **109**.

---

## [2026-09-25]

### Added — GPT-6 Sol and GPT-6 Luna
- **`openai/gpt-6-sol`** ($2.00/M in · $10.00/M out, cached $0.20/M, **1M context**, 128K max output, vision) — the cost-efficient GPT-6 tier below the Astra flagship, for complex coding and agentic work.
- **`openai/gpt-6-luna`** ($0.10/M · $0.50/M, cached $0.01/M, **1M context**, 128K max output, vision) — the smallest GPT-6 tier.
- Like `gpt-6-astra`, both reprice the whole request at 2x input and cached rates, 1.5x output once the prompt exceeds 272K tokens — `gpt-6-sol` is $4.00/$15.00 above the threshold — as OpenAI bills it.
- Unlike Astra, both accept `reasoning_effort: "none"`. Both reject `temperature` other than 1, `top_p`, penalties, `logprobs` and `stop`; `reasoning_effort: "max"` is rejected upstream despite the model page listing it (since 2026-10-09 the gateway accepts it; see that entry).
- Both serve Flex (`service_tier: "flex"`, half the standard rate), verified with a paid call on 2026-09-26 against a no-tier control.

---

## [2026-09-08]

### Added — Claude Fable 5.1, Grok 4.6
- **`anthropic/claude-fable-5.1`** ($10.00/M · $50.00/M, cached $0.25/M, **1M context**, 128K max output, vision) — Anthropic's most capable model, successor to Fable 5 in the same tier at the same price. It rejects a forced tool choice; the gateway serves `tool_choice: "required"` or a named tool as `auto`. Anthropic's dashed id `claude-fable-5-1` resolves too.
- **`xai/grok-4.6`** ($2.00/M · $6.00/M, cached $0.50/M, **500K context**, vision, reasoning effort) — doubles to $4.00/$12.00 once a prompt reaches 200K tokens.

---

## [2026-09-07]

### Added — GPT-5.1
- **`openai/gpt-5.1`** ($1.25/M · $10.00/M, **400K context**, 128K max output, vision and tools).

### Fixed — long-context tier removed where OpenAI does not charge one
- `openai/gpt-5.2`, `gpt-5.2-pro`, `gpt-5.3-codex`, `gpt-5.4-mini` and `gpt-5.4-nano` were repricing requests above 272K prompt tokens; OpenAI bills those five flat. They are flat now.

---

## [2026-09-05]

### Added — GPT-6 Astra
- **`openai/gpt-6-astra`** ($10.00/M · $50.00/M, cached $1.00/M, **1M context**, 128K max output, vision) — OpenAI's GPT-6 flagship for long-horizon agentic work and computer use. 2x input / 1.5x output above 272K prompt tokens ($20.00/$75.00). It rejects `reasoning_effort: "none"`.

### Fixed — GPT-5.6 Sol at OpenAI's cut price
- **`openai/gpt-5.6-sol`** and **`openai/gpt-5.6-sol-pro`** bill $4.00/$20.00, following OpenAI's 2026-08-21 cut from $5.00/$30.00.

---

## [2026-08-30]

### Added — Qwen3.8 Flash, DeepSeek V4 Flash Vision, MiMo-V2.5
- **`qwen/qwen3.8-flash`** ($0.15/M in · $0.47/M out, 1M context, **image input**) — 125B MoE with GDN+QSA hybrid attention. Alibaba positions it above Qwen3.7 **Plus**, which we sell at $0.32/$1.28, so it is both newer and cheaper than the tier it beats.
- **`deepseek/deepseek-v4-flash-vision-exp`** ($0.44/M · $1.32/M, 1M context, **image input**) — our first DeepSeek model that takes images. Priced at DeepSeek's **peak** rate, since their new peak/off-peak split (peak 01:00–04:00 and 06:00–10:00 UTC, Mon–Fri) would otherwise put it below cost for seven hours every weekday.
- **`xiaomi/mimo-v2.5`** ($0.14/M · $0.28/M, 1M context, **image input**) — the natively multimodal MiMo SKU, distinct from (and a third the price of) the text-only `mimo-v2.5-pro` we already listed.
- All three were probe-verified with real completions — and real image input — before listing.

### Fixed — two GPT-5.6 Pro SKUs were unroutable, not just mispriced
- OpenAI raised **`openai/gpt-5.6-terra-pro`** to $2.00/$12.00 and **`openai/gpt-5.6-luna-pro`** to $0.20/$1.20. Our catalog still carried the old $1.00/$6.00 and $0.10/$0.60, and the gateway hands upstream a cost ceiling derived from the catalog price — so every call was rejected with "no endpoints satisfy the max price". Luna Pro (no fallback) returned a hard error; Terra Pro silently fell through to its cheaper fallback while billing Terra Pro's rate. Both are repriced to the current upstream rate.
- Visible chat models are now **76**; total catalog **100**.

---


### Changed — free tier rebuilt after NVIDIA retired four of the five free models
- Delisted **`nvidia/step-3.7-flash`**, **`nvidia/nemotron-nano-9b-v2`** and **`nvidia/nemotron-nano-12b-v2-vl`** (published 410 Gone on both passes of a live `--real` probe) and **`nvidia/mistral-nemotron`** (still listed upstream, but a completion never returns: >150s, zero bytes, both passes). Calls pinned to any of these ids are redirected to a healthy free model and still return 200.
- Also 410: the hidden **`nvidia/nemotron-super-49b`**, which was simultaneously the free cascade's tertiary rung and the fallback of its primary — both retargeted in the same change.
- Added **`nvidia/nemotron-3.5-lightning`** (thinking-mode reasoning, 131K context, ~35 tok/s), **`nvidia/nemotron-3-nano-30b`** (~121 tok/s, the fastest free model in the catalog) and **`nvidia/llama-3.2-11b-vision`** (Meta Llama 3.2, 128K context, image input) — each verified with a real completion through the gateway before listing.
- **`nvidia/gpt-oss-120b`** and **`nvidia/gpt-oss-20b`** recovered upstream and no longer redirect elsewhere.
- **`nvidia/nemotron-3.5-lightning`** and **`nvidia/nemotron-3-nano-omni-30b-a3b-reasoning`** now serve from a larger free-tier capacity pool, with their previous route kept as the fallback — same models, 4.9s median against 16.3s, and Lightning gains a **1M-token context** (was 131K). Image input verified through the new route before moving the vision model.
- Added three more free models: **`nvidia/nemotron-3-ultra-550b`** (550B/55B MoE, **1M context** — the largest free model in the catalog), **`cohere/north-mini-code`** (compact coding, sub-second) and **`poolside/laguna-xs-2.1`** (coding, ~161 tok/s).
- Visible chat models are now **73** (was 71); total catalog **97**; free models **7** (was 5).

### Fixed — an upstream error delivered as HTTP 200 no longer reads as an empty answer
- OpenAI-compatible relays can answer `200` with an error object and no `choices` when the provider behind them fails (`{"error":{"message":"Upstream error from Nvidia: Service temporarily overloaded","code":502}}`). The gateway treated that as a successful empty completion, so the fallback chain, the free-tier health breaker and the retry classifier all saw a success — and a paid model still billed the minimum charge. Both the blocking and the streaming path now rethrow it as a real upstream error.

### Fixed — 402 responses now carry the payment challenge in the body, not just the headers
- Every `402 Payment Required` body now spreads `x402Version` and `accepts` at the top level, mirroring the signed challenge that has always lived in the `PAYMENT-REQUIRED` / `X-Payment-Required` / `WWW-Authenticate` headers. Pre-v2-era x402 clients (early `x402-fetch`/`x402-axios`, and some third-party wrappers) only ever parsed the body; finding no top-level `accepts` there, they silently gave up instead of auto-paying — invisible in our logs, indistinguishable from organic non-conversion.
- Applies across every paid endpoint — chat completions, responses, messages, images, video, music, speech, search, market data, RPC, Modal sandboxes, RealFace, Virtual Portrait, and Polymarket funding. A route's own fields still win on any key collision with the mirrored ones. (BlockRunAI/blockrun#446)

---

## [2026-08-29]

### Removed — OpenAI GPT-5.3
- Delisted **`openai/gpt-5.3`** — OpenAI has deprecated it upstream. Requests that still name it are redirected to **`openai/gpt-5.2`** (same $1.75/M in · $14.00/M out), so existing callers keep working; `openai/gpt-5.3-codex` is unaffected.
- Visible chat models are now **71** (was 72); total catalog **95** across chat, image, video, music, speech, and sound effects.

---

## [2026-08-27]

### Added — Z.AI GLM-5.3 Flash, the first natively multimodal GLM-5
- Added **`zai/glm-5.3-flash`** ($0.15/M in · $0.50/M out, **1M context**, 131,072 max output, image input, always-on reasoning) — a 320B/18B hybrid-attention MoE that takes screenshots and rendered UI directly into the coding loop. Verified live on Z.AI before listing: real completions, tool calls, streaming, and vision.
- Priced at Z.AI's **list** rate. Z.AI is running a 50% launch promotion through **2026-09-09**; we list the post-promotion price rather than one that would lapse under our cost two weeks later.
- Thinking cannot be disabled on the 5.3 generation, and does not need to be — unlike GLM-5/5.1/5.2, it returns content alongside its reasoning.
- **`zai/glm-5.3`** ($1.40/$4.40, 1M context), launched 2026-08-19, is now listed in the model reference table as well.
- Visible chat models are now **72** (was 71); total catalog **96** across chat, image, video, music, speech, and sound effects.

### Changed — Reasoning rides in `reasoning_content`, never as tool-call `content`
- **`/v1/chat/completions`** non-streaming responses now carry a model's chain of thought on **`choices[].message.reasoning_content`**, the same field streaming has always used for `delta.reasoning_content`. It is optional and absent when the model produced no reasoning. Claude thinking, DeepSeek, GLM, MiniMax, Kimi and open-weight reasoning models all populate it. (#423)
- An assistant turn that carries **`tool_calls` now has `content: ""`**, as the OpenAI spec intends. Previously the gateway rescued the empty content with the model's raw reasoning, so Anthropic-format clients rendered the chain of thought as a visible text block ahead of the `tool_use`, and clients echoing history fed reasoning back as content. Turns with no tool calls and no answer still receive the reasoning text as `content` so a paid call never returns a blank string. (#422)
- `/v1/messages` builds a leading `thinking` block from the same field, so streaming and non-streaming Anthropic-format responses finally have the same shape.

---

## [2026-08-26]

### Changed — Payment-verification 402s carry a machine-readable `code`
- Every BlockRun-native paid endpoint now answers a failed `PAYMENT-SIGNATURE` with `402` and a **`code`** a client can branch on instead of parsing prose: **`PAYMENT_UNFUNDED`** (the on-chain simulation reverted — usually an empty wallet, or an authorization outside its validity window), **`PAYMENT_BLOCKHASH_STALE`** (a Solana-signed transaction pinned to a blockhash that expired — re-sign against a fresh one and resend; nothing was charged), **`PAYMENT_REPLAY`** (nonce already used), and **`PAYMENT_INVALID`** for everything else. Previously only `/v1/chat/completions` classified failures; the other paid routes returned a bare `{error, details}`.
- The facilitator's own explanation is now folded into `debug` rather than only logged, so a rejection says *which* failure it was. Verification always runs before settlement, so any of these codes means nothing was charged.
- The vendor-compatible `/v1/messages`, `/v1/responses` and Gemini-native endpoints keep their vendor error schemas and do not carry the field. (commit ac50282)

---

## [2026-08-19]

### Added — Z.AI GLM-5.3
- Added **`zai/glm-5.3`** ($1.40/$4.40 per 1M, **1M context**, 131,072 max output). Thinking is always on for this generation and cannot be disabled — unlike GLM-5/5.1/5.2 it returns content alongside its reasoning, so no gateway workaround is applied. (#397)

---

## [2026-08-13]

### Added — xAI Grok Imagine Video 1.5, and official resolution tiers on both Grok video SKUs
- Added **`xai/grok-imagine-video-1.5`** (image/text-to-video, 480p/720p/**1080p**, up to 15s, native audio) at xAI's official per-second rates: **$0.08/s @480p** (default), **$0.14/s @720p**, **$0.25/s @1080p**. (#380)
- **`xai/grok-imagine-video`** moved to the same tiered model: **$0.05/s @480p** (default) and **$0.07/s @720p**; 1080p/4K are rejected with a `400` before payment. `resolution` is now a billing tier and is pinned in the quote, so the price you sign is the tier you get. (#378)
- Both Grok SKUs charge the official rate **exactly** (no 5% media margin) plus a flat **$0.001 per generation**, disclosed as `perGenerationFee` in the 402 price block alongside `pricePerSecond` for the billed tier; the flat $0.001 transaction fee applies on top. `aspect_ratio` (incl. `3:2` / `2:3`) is now validated and forwarded — it was previously accepted and silently dropped. (#379, #381)

---

## [2026-08-12]

### Added — Seedance 2.0 Mini
- Added **`bytedance/seedance-2.0-mini`** at **$0.0797/sec** (480p/720p with audio, 4–15s) — roughly half the rate of `seedance-2.0-fast` for the same 720p output, the sensible default for volume. Supports the same image, first/last-frame and RealFace inputs as the rest of the 2.0 family. (#366, #369)

---

## [2026-08-08]

### Changed — Per-token chat now bills at list price, with no platform margin
- Every per-token chat model on `/v1/chat/completions`, `/v1/messages` and `/v1/responses` is now priced at the maker's list rate with **0% platform margin** (was 5%). The flat **$0.001 per-request transaction fee** is unchanged and is the only thing BlockRun adds to a chat call. Image, video, music, speech and Live Search keep their 5% margin. (#354)
- Three prices were corrected in the same pass: **`deepseek/deepseek-chat`** and **`deepseek/deepseek-reasoner`** to **$0.14/$0.28** (from $0.20/$0.40, per DeepSeek's current list), and **`zai/glm-5`** to **$1.00/$3.20** (from $0.60/$1.92 — Z.AI had raised its standard rate).
- **Images**: a client that loses the response to an inline image generation can now retry with the **same** signed authorization and get the job it already paid for back (`402` / `PAYMENT_REPLAY` now carries `job_id` and `poll_url`) instead of being told to sign — and pay — again. (#346)

---

## [2026-08-07]

### Added — Seedance 2.5, and the Seedance family repriced
- Added **`bytedance/seedance-2.5`** — **4–30s** clips (double the 2.0 ceiling) at a **720p** ceiling, $0.315/sec. It is not a straight upgrade over 2.0, which keeps the 4K ceiling at 4–15s; both stay listed. Duration always defaults to 5s (the model's own "-1, pick for me" default is never forwarded, since the price is signed before generation). (#351)
- The rest of the family moved to current per-second rates: `seedance-1.5-pro` $0.070/sec, `seedance-2.0-fast` $0.165/sec, `seedance-2.0` $0.227/sec (720p, 5s default; 1080p and 4K scale by area). Per-model resolution and duration limits are now derived from the model's own parameter schema and enforced before the 402. (#353)

---

## [2026-08-05]

### Changed — Discovery now lists every live endpoint, with derived prices
- `/.well-known/x402` and `openapi.json` now publish the full live surface — Surf, 0x, DefiLlama, the templated Predexon paths, every RPC chain, and the first-party phone, voice, music, RealFace, Portrait, Polymarket-funding, onramp and catalog endpoints — instead of a hand-maintained subset. Every published price is derived from the same constant the 402 signs, which corrected five stale literals (Predexon, phone buy/lookup/list, DefiLlama). (#336)
- Six dead prediction-market endpoints were de-registered (`matching-markets`, `matching-markets/pairs`, `markets`, `listings`, `outcomes/{id}`, `dflow/*`). (#332, #336)

---

## [2026-08-03]

### Changed — GPT-5.6 Luna is 80% cheaper, Terra 20%, passed through in full
- OpenAI cut GPT-5.6 pricing on **2026-07-30**. Both cuts are now live on the gateway: **`openai/gpt-5.6-luna`** goes to **$0.20/$1.20 per 1M** (from $1.00/$6.00, **-80%**) and **`openai/gpt-5.6-terra`** to **$2.00/$12.00** (from $2.50/$15.00, **-20%**). Long-context tiers follow at $0.40/$1.80 and $4.00/$18.00.
- **`openai/gpt-5.6-sol` is unchanged** at $5.00/$30.00 — OpenAI left the flagship alone. Luna now costs less than `gpt-5.4-mini`.
- We passed the cut through rather than keeping the spread. Every other OpenAI model in the catalog was re-checked against the published rates in the same pass and already matched.
- Fallbacks moved with the prices: Terra now falls back to `gpt-5.4-mini` and Luna to `gpt-4o-mini`. The previous targets were not repriced by OpenAI, so they now cost more than the primaries bill and would settle below cost on every failover.

### Added — Eight models: Gemini 3.6 Flash, GPT-5.6 Pro tiers, Qwen3.7 Plus/Flash, Nano Banana 2
- **`google/gemini-3.6-flash`** ($1.50/$7.50 per 1M) and **`google/gemini-3.5-flash-lite`** ($0.30/$2.50). Thinking is always on for both — they reject a zero thinking budget upstream, which the gateway no longer sends.
- **`openai/gpt-5.6-sol-pro`** ($5.00/$30.00), **`openai/gpt-5.6-terra-pro`** ($1.00/$6.00), **`openai/gpt-5.6-luna-pro`** ($0.10/$0.60) — the pro reasoning modes behind ChatGPT Pro. Served on `/v1/chat/completions`; `/v1/responses` now gates on the OpenAI model family rather than on the id prefix.
- **`qwen/qwen3.7-plus`** ($0.32/$1.28, 131K max output) and **`qwen/qwen3.7-flash`** ($0.03/$0.13) complete the Qwen3.7 line; both are reasoning models.
- **`google/nano-banana-2`** ($0.09/image, 1024×1024) on both `/v1/images/generations` and `/v1/images/image2image`. (#329)

### Changed — RPC upstream faults are ours, not yours
- `/v1/rpc/{network}`: an upstream timeout, credential failure or 5xx now returns **`502` with `Retry-After: 30`** and releases your payment nonce, so an SDK retry with the same signed header succeeds instead of dying as a false `PAYMENT_REPLAY`. A known chain's upstream `404` is reported as our stale slug, not a caller error. (#324, #327, #328)

---

## [2026-08-02]

### Changed — The 402 tells you what to fix
- **`/v1/chat/completions`**: an unfunded wallet now gets `402` / **`PAYMENT_UNFUNDED`** with a plain-language explanation instead of "message a human on Telegram". One empty wallet had retried 292 times against the old message. (#322)
- The chat `402` body's `price.amount` now equals the amount the header signs, **transaction fee included**. It had been quoting the pre-fee price, under-stating a floored call by the whole $0.001 fee. (#321)
- When the gateway serves a smaller `max_tokens` than you asked for (model ceiling or context headroom), the response now says so: **`X-Max-Tokens-Capped: true`**, `X-Max-Tokens-Requested`, `X-Max-Tokens-Effective`. Headers only, only when the clamp bit; bodies are unchanged. (#271)

---

## [2026-07-29]

### Changed — Transaction fee back to $0.001
- The flat per-request transaction fee added to every paid call returns to **$0.001** (it had been $0.002 since 2026-07-11). The smallest possible paid chat call is therefore $0.002 all-in. Every published minimum was swept to match. (#319, #320)

---

## [2026-07-24]

### Added — Anthropic Claude Opus 5, live on launch day
- Added **`anthropic/claude-opus-5`** ($5.00/$25.00 per 1M, **1M context**, 128K max output, adaptive thinking, vision), Anthropic's newest flagship — a step-change over Opus 4.8 for deep reasoning and agentic coding at the same price. Verified live before listing.
- `claude-opus-4.8` stays listed and routable at the same rates.
- Visible chat models are now **64** (was 61); total catalog **84** across chat, image, video, music, speech, and sound effects.

---

## [2026-07-20]

### Added — Qwen3.7 Max (Alibaba flagship)
- Added **`qwen/qwen3.7-max`** ($1.48/$4.43 per 1M, **1M context**), Alibaba's Qwen flagship — the Max tier, strong reasoning + coding + agentic tool use. Verified live before listing. Fills the gap where the only Qwen models were the free tier.
- Visible chat models are now **61** (was 60); total catalog **81** across chat, image, video, music, speech, and sound effects.

---

## [2026-07-17]

### Added — Moonshot Kimi K3
- Added **`moonshot/kimi-k3`** ($3.00/$15.00 per 1M, **1M context**, image + text input, returns `reasoning_content`), Moonshot's new flagship — a 2.8-trillion-parameter open MoE. Verified live on release day with real completions, tool calls, and vision before listing.
- `kimi-k3` replaces `kimi-k2.7` as the featured Kimi. K2.7 is now hidden from the public list but remains routable, and new traffic auto-prefers K3 via `fallbackModel` chaining.

---

## [2026-07-13]

### Added — xAI Grok 4.5
- Added **`xai/grok-4.5`** ($2.50/$9.00 per 1M, 500K context, vision + reasoning), xAI's flagship. Live Search supported (+$0.025/source). Verified with real completions on every serving route before listing.

### Changed — Grok long-context pricing now mirrors xAI's official 2x tier
- xAI bills the Grok family at **2x above 200K prompt tokens**. BlockRun now applies the same tier: once a request's prompt reaches 200K tokens, the whole request reprices at the long-context rate — `grok-4.5` $5.00/$18.00, `grok-4.3` $3.00/$8.00, `grok-build-0.1` $3.00/$6.00, `grok-4.20` $4.00/$12.00 per 1M. Below 200K, base rates are unchanged.
- `grok-4.5` fallback set to `grok-4.20-reasoning` (Live-Search-capable) so a failover never silently drops search.

---

## [2026-07-09]

### Added — OpenAI GPT-5.6 family (Sol / Terra / Luna), live on GA day
- Added all three GPT-5.6 tiers the day OpenAI moved them to general availability: **`openai/gpt-5.6-sol`** ($5.00/$30.00 per 1M — flagship reasoning/coding/agentic), **`openai/gpt-5.6-terra`** ($2.50/$15.00 — balanced), **`openai/gpt-5.6-luna`** ($1.00/$6.00 — high-volume, latency-sensitive). 1M context each. All verified with real completions and tool calls before listing.
- `gpt-5.6-sol` is now the featured OpenAI flagship (replaces `gpt-5.5` on the homepage table at the same price; gpt-5.5 remains available).
- Gateway compatibility handled transparently: GPT-5.6 rejects function tools on `/v1/chat/completions` unless `reasoning_effort` is explicitly `"none"` — BlockRun sets this automatically whenever tools are present, so agent frameworks work unchanged.

---

## [2026-06-28]

### Added — `response_format: json_schema` (OpenAI structured outputs)
- **`/v1/chat/completions`** now accepts `response_format: {"type":"json_schema","json_schema":{…}}` and forwards it verbatim. Schema-guaranteed output is enforced natively on OpenAI (GPT) models; other providers receive it on a best-effort passthrough. Previously only `json_object`/`text` were accepted (any other `type` returned a `400`).
- The `thinking` block is also accepted more leniently: `{"type":"disabled"}` and blocks without `budget_tokens` no longer `400`.

---

## [2026-06-24]

### Added — Real 4K on Seedance 2.0
- `bytedance/seedance-2.0` now accepts `resolution: "4K"` and renders **true 3840×2160** (re-verified with ffprobe). Billed at **9× the 720p token rate** (area-proportional, same basis as 1080p=2.25×).
- 4K is **seedance-2.0 only** — `seedance-1.5-pro` and `seedance-2.0-fast` still cap at `1080p`/`1K` and return `400` for `4K`. `2K` remains unavailable on all Seedance models (not produced upstream).

### Changed — Seedance video max duration raised
- `bytedance/seedance-2.0` and `bytedance/seedance-2.0-fast`: max duration **10s → 15s**.
- `bytedance/seedance-1.5-pro`: max duration **10s → 12s**.
- Default duration stays 5s; price scales linearly with duration (Seedance is token-metered, so a 15s clip costs 3× a 5s clip at the same resolution). Services page copy updated from "5–10s" to "5–15s".

---

## [2026-06-22]

### Added — Cache and reasoning tokens surfaced in usage fields
- Non-stream Claude (`/v1/messages` and OpenAI-compat) responses now emit `cached_creation_tokens` (cache-write count) under `prompt_tokens_details`.
- Streaming responses now surface `reasoning_tokens` under `completion_tokens_details`.
- Pricing is unchanged — these fields are reporting-only so callers can reconcile their own ledger 1:1 against ours.

---

## [2026-06-18]

### Changed — `context_management` now requires the `anthropic-beta` header
- **`/v1/messages`**: sending `context_management` without the `anthropic-beta` header now returns a **400 at the gateway edge** (previously the field passed through and silently degraded). Add the `anthropic-beta` header when using `context_management`.

### Changed — Rejected sampling params stripped on native Claude paths
- Opus 4.7 / Opus 4.8 reject `temperature`, `top_p`, and `top_k`. These params are now stripped on the native `/v1/messages` path so the request stays native (keeps cache fields and the native `msg_` id) instead of falling back to a lossy path. The params are dropped, not honored, for those two models.

### Changed — Model identity injection defaults off
- The system-prompt model-identity directive is no longer appended by default (it had been adding ~40–130 phantom billed input tokens). Reconciled `input_tokens` now matches exactly what you sent.

---

## [2026-06-17]

### Models — GLM-5.2 added as Z.AI flagship
- **Added `zai/glm-5.2`** — **1M-token context**, 262,144 max output, pricing **$1.40/M in · $4.40/M out** ($0.26/M cached). Now featured on the homepage models strip.
- `gpt-5.1` / `gpt-5-pro` routing corrected so those ids serve the genuine models rather than a substitute.

---

## [2026-06-12]

### Models — Kimi K2.7 added as Moonshot flagship
- **Added `moonshot/kimi-k2.7`** — **256K context**, image + video input, returns `reasoning_content`. Pricing **$0.95/M in · $4.00/M out**. Earlier Kimi versions remain routable but are hidden from the public list.

### Added — Video `input_type` param + `usage` block on Seedance responses
- `/api/v1/videos/generations` accepts an optional validated `input_type` enum (`text | image | first_last_frame | reference`); when supplied it must match the seed fields actually sent, otherwise the request returns a 400 before any charge.
- Completed video poll responses now include a `usage` block (`total_tokens`).

### Added — Per-call completion id for 1:1 reconciliation
- Chat responses now carry the completion id (`chatcmpl-…` / `msg_…`) and image/video responses carry a per-call id, surfaced publicly as `id`, so payers can join their ledger to ours.

---

## [2026-05-24 — late]

### Changed — Virtual Portrait enrollment dropped to $0.01 (parity with RealFace)
- **`POST /api/v1/portrait/enroll`**: $0.50 → **$0.01 USDC**. Storing an enrolment costs us nothing, so per-enrollment margin was always trivial; the old $0.50 was friction without offsetting cost. Now matches RealFace pricing — both are 1¢ to encourage adoption, and we make our money on the downstream Seedance per-clip revenue.
- All UI, docs, video-playground tooltips, and asset-storage comments updated to reflect the new price.

## [2026-05-24]

### Added — RealFace enrollment (real-person likeness, no KYC)
- **`POST /api/v1/realface/init`** + **`POST /api/v1/realface/enroll`** — full RealFace flow now live. The rights-holder scans a QR on their phone and completes a brief liveness check (nod + blink, ~1 minute), BlockRun's backend uploads the face photo and waits for an upstream biometric match, returns a `ta_xxxxxx` id usable as `real_face_asset_id` on Seedance 2.0 / 2.0-fast. **$0.01 USDC per enrollment** (promotional pricing), one-time. See [RealFace API reference](../api-reference/realface.md).
- **No KYC required.** No government ID, no account login, no name verification. Only a face-match between the live H5 capture and the photo you supply. Biometric data flows phone → upstream identity service directly, never touches BlockRun servers.
- **`GET /api/v1/realface/status?groupId=…`** — free polling endpoint, used by the studio UI to detect H5 completion.
- **`GET /api/v1/wallet/<address>/realfaces`** — symmetric to `/portraits`, lists a wallet's enrolled RealFaces.
- **[blockrun.ai/studio/realface](https://blockrun.ai/studio/realface)** — web UI: connect wallet → upload image URL → click Start → QR + countdown → poll for H5 completion → sign payment → copy `ta_xxx`.
- **Video playground dropdown** now combines Virtual Portrait + RealFace assets into a single `real_face_asset_id` selector, grouped by type.
- Header **Models** dropdown adds "RealFace Studio".

### Reversed — earlier 2026-05-22 "RealFace removed" entry
- The 2026-05-22 changelog entry "Removed — RealFace" was based on an integration that was blocked by an upstream webhook bug at our inference partner. The partner shipped a fix on 2026-05-24; we verified the end-to-end flow (group active after H5 → photo upload → `ta_xxx` active in 6s → Seedance video generated in 86s using the enrolled face). The original conclusion that RealFace requires KYC was wrong — actual flow is liveness-only (nod + blink), no ID or account binding.

---

## [2026-05-22]

### Added — Virtual Portrait enrollment (no KYC)
- **`POST /api/v1/portrait/enroll`** — $0.50 USDC per enrollment, x402-gated. Registers an AI-generated character image as a Virtual Portrait and returns a `ta_xxxxxx` id usable as `real_face_asset_id` on Seedance 2.0 / 2.0-fast. Settlement happens only after enrollment succeeds — no charge on upload failure. See [Virtual Portrait API reference](../api-reference/virtual-portrait.md).
- **`GET /api/v1/wallet/<address>/portraits`** — lists the portraits a wallet has enrolled. Free, rate-limited (20 req/hr/IP, shared with the wallet-reconciliation bucket).
- **[blockrun.ai/studio/portrait](https://blockrun.ai/studio/portrait)** — web UI: connect wallet → name + image URL → sign → copy `ta_xxx`. Existing portraits listed below the form.
- **Video playground** at `/models/bytedance-seedance-2.0-fast` (and 2.0 Pro) now shows a dropdown of the connected wallet's enrolled portraits instead of asking users to paste a `ta_xxx` manually.
- Header **Models** dropdown now exposes "Portrait Studio".

### ~~Removed — RealFace (real-person likeness) is no longer offered~~ *(reversed on 2026-05-24, see latest entry)*
- ~~BlockRun does not offer real-person likeness in video generation.~~ This conclusion was wrong — upstream had a webhook bug that made the group never transition to active; once fixed, the flow works without KYC. RealFace was reinstated on 2026-05-24.

### Changed — Seedance defaults bumped to 720p + synced audio
- `/api/v1/videos/generations` now defaults `resolution: "720p"` for all Seedance models (was 480p). Override by passing an explicit `resolution` (`360p` / `480p` / `720p` / `1080p`; `1080p` is the max — `2K`/`4K` are rejected with a `400`).
- `/api/v1/videos/generations` now defaults `generate_audio: true` for text-to-video Seedance calls (`false` for image-conditioned or `real_face_asset_id` calls, where audio defaults are off per upstream guidance). Pass an explicit boolean to override.
- Output now matches the model maker's own output — same resolution, same multimodal audio path. Per-clip cost ≈ 2× the old 480p baseline because Seedance meters by tokens and 720p doubles the per-second count.
- Updated pricing table: **$0.46 / $1.19 / $1.49** per 5s 720p clip for 1.5-pro / 2.0-fast / 2.0 (was $0.22 / $0.57 / $0.71 at 480p, text-to-video).
- `tokensPerSecondAtDefault` updated to **20,256** in the model catalog (was 10,128).

### Fixed — Seedance copyright-filter UX
- The video playground now distinguishes Seedance's content-policy rejections from generic errors. On rejection, users see a clear "You were not charged" message + suggestions (rephrase with generic descriptors, switch to Grok Imagine Video, or enroll a Virtual Portrait for consistent characters).

---

## [2026-05-18]

### Added — Surf crypto data partnership
- **`/api/v1/surf/*`** — 83 crypto data endpoints in three flat price tiers ($0.001 / $0.005 / $0.02), covering CEX prices, on-chain SQL (sub-second ClickHouse, 80+ tables), Polymarket/Kalshi/dFlow prediction markets, wallet labels (smart-money, KOL, exchange), social mindshare, AI-curated news, and project/fund/token/wallet search. Payment settles 1:1 directly to Surf's treasury — BlockRun takes no margin in exchange for being the discovery + x402 layer. See Surf API reference (since removed: Surf was retired on 2026-09-06 and `/api/v1/surf/*` now answers `410`).
- **`blockrun_surf` MCP tool** added to the BlockRun MCP server.
- Surf added as a partner in [Ecosystem](ecosystem.md).

### Added — Phone & Voice partnership (Bland.ai + Twilio)
- **`/api/v1/voice/call`** — outbound AI conversation calls. **$0.54 flat per call** (up to 30 min, default 5 min). Bland.ai upstream.
- **`/api/v1/phone/numbers/buy`** — provision a wallet-owned US/CA phone number for $5 (30-day lease). Twilio upstream. Ownership recorded in Firestore against the calling wallet — only that wallet can use the number as caller ID or renew it.
- **`/api/v1/phone/numbers/renew`** — extend lease by 30 days for $5.
- **`/api/v1/phone/numbers/list`** — list a wallet's active numbers.
- **`GET /api/v1/voice/call/{id}`** — free polling endpoint for call status / transcript / recording.
- See [Phone & Voice API reference](../api-reference/voice-phone.md).

### Added — RealFace for Seedance video *(deprecated 2026-05-22 — see [Removed](#removed-realface-real-person-likeness-is-no-longer-offered-reversed-on-2026-05-24-see-latest-entry))*
- `bytedance/seedance-2.0-fast` and `bytedance/seedance-2.0` now accept a `real_face_asset_id` parameter (`ta_xxxxxx` format) for face-reference image-to-video. Asset IDs are managed in the upstream RealFace catalog.
- **Superseded by [Virtual Portrait enrollment](../api-reference/virtual-portrait.md) (2026-05-22)** — the API field name is preserved, but the only supported asset type is now a BlockRun-issued Virtual Portrait (`POST /v1/portrait/enroll`). Real-person likeness is not offered.

### Added — Brand: Franklin → Franklin Agent
- Renamed the autonomous-agent product across the entire site, docs, and SDKs. Repo (`BlockRunAI/Franklin`) and CSS unchanged; surface copy now consistently says "Franklin Agent" to disambiguate from the personal name.

### Changed — Seedance pricing migrated to per-M-token
- Old per-second pricing ($0.03–$0.30 / sec) is deprecated. New per-M-token pricing aligned with our upstream provider:
  - `seedance-1.5-pro`: $4.32/M tokens (flat, 480p default)
  - `seedance-2.0-fast`: $11.20/M (text-only) or $6.60/M (with image input)
  - `seedance-2.0`: $14/M (text-only) or $8.60/M (with image input)
- Default resolution is 480p (upstream default). Effective rate at 10,128 tok/sec.

### Added — Rate-limit transparency
- 429 responses now carry `Retry-After` (RFC-7231 standard) + `X-RateLimit-Source: <provider>` headers, plus body fields `code: "RATE_LIMITED"`, `source`, `retry_after_seconds`. Clients can fail over to a same-tier model on a different provider, or honor the retry interval. See [Rate Limits](../api-reference/rate-limits.md) — there is no platform-side QPS/RPM/TPM quota on paid inference; upstream provider limits apply.

---

## [2026-04-25]

### Models
- **Added `openai/gpt-5.5`** — released 2026-04-23, first fully retrained base since GPT-4.5. 1M context, 128K output, native agent + computer use. Pricing: $5.00 / $30.00 per 1M tokens.
- Promoted `openai/gpt-5.5` to `FEATURED_MODEL_IDS` (replaces `openai/gpt-5.4` as the OpenAI flagship surfaced on the homepage and discover pages).

### SDK Updates
- Python SDK (`blockrun-llm`) **0.17.0**: `PREMIUM_TIERS["MEDIUM"]` primary now `openai/gpt-5.5`; `gpt-5.4` demoted to first fallback. `estimate_cost` baseline rebased from $2.50/$15 to $5.00/$30 to match the new flagship. `__version__` and `VERSION` reconciled (was 0.16.1 vs 0.15.0).
- TypeScript SDK (`@blockrun/llm`) **1.11.0**: catalog refreshed with `openai/gpt-5.5`. `VERSION` and `package.json` reconciled (was 1.9.0 vs 1.10.1).
- Go SDK (`blockrun-llm-go`) **0.4.0**: `RoutingPremium.TierMedium` primary now `openai/gpt-5.5` (was `gpt-5.4`).

---

## [2026-04-17]

### Added — xAI Grok Imagine
- **Video generation** — new endpoint `POST /api/v1/videos/generations` with `xai/grok-imagine-video` ($0.050/sec, 8-second clips, text or image-to-video). The endpoint handles xAI's async job + polling internally so callers get the MP4 URL in a single request. See [Video Generation](../api-reference/video-generation.md).
- **Grok Imagine image models** — `xai/grok-imagine-image` ($0.02/image) and `xai/grok-imagine-image-pro` ($0.07/image) added to `POST /api/v1/images/generations`.
- **Grok 4.20 chat models** (hidden, API-routable) — `xai/grok-4.20-reasoning`, `xai/grok-4.20-non-reasoning`, `xai/grok-4.20-multi-agent`. 2M context, vision-capable, $2/M in · $6/M out.

### Added — Permanent media URLs via GCS backup
- Every generated image and video is now mirrored to BlockRun's Google Cloud Storage bucket and returned through a blockrun-hosted proxy URL (`/api/media/...`). Upstream URLs from `imgen.x.ai` and `vidgen.x.ai` are temporary — the returned `url` is permanent.
- Image/video responses now include:
  - `url` — permanent proxy URL (falls back to upstream if the backup step fails)
  - `source_url` — original upstream URL (for debugging / comparison)
  - `backed_up` — boolean indicating whether GCS mirroring succeeded

### API Changes
- `GET /api/v1/models` now includes video models with `billing_mode: "per_second"` and `pricing: { per_second, default_duration_seconds, max_duration_seconds }`.

---

## [2026-03-24]

### API Changes
- `/api/v1/models` now returns extended metadata for each model: `name`, `description`, `context_window`, `max_output`, and `categories`
- Model categories indicate capabilities: `chat`, `reasoning`, `coding`, `vision`

### Models
- 33 visible models across 9 providers (Base), 31 on Solana
- Added GPT-5.4 Mini ($0.75/$4.50, 400K context)
- Added GPT-5.4 Nano, GPT-5.3, GPT-5.3 Codex
- Added Claude Opus 4.6 (1M context), Claude Sonnet 4.6
- Added Gemini 3.1 Pro, Gemini 3 Pro Preview, Gemini 3.1 Flash Lite
- Added NVIDIA Kimi K2.5 (free tier)
- Removed xAI/Grok, Qwen, and legacy GPT-4 family from visible lineup (hidden, still routable via API)

### SDK Updates
- TypeScript SDK (`@blockrun/llm`) v1.4.3: Model type now includes `categories`, `contextWindow`, `maxOutput`, properly mapped from API
- MCP Server (`@blockrun/mcp`) v0.4.2: `blockrun_models` shows context window and categories, smart routing updated to current models

### MCP Smart Routing
- `fast`: Gemini Flash, GPT-5 Mini
- `balanced`: GPT-5.4, Claude Sonnet 4.6
- `powerful`: GPT-5.4, Claude Opus 4.6
- `cheap`: NVIDIA free models, DeepSeek, Gemini Flash
- `reasoning`: o3, o1, DeepSeek Reasoner

---

## [Unreleased]

### Added
- **Continue Integration** — ClawRouter merged as a native provider in [Continue](https://github.com/continuedev/continue) (32K+ ⭐), the open-source AI code assistant. Users can now select ClawRouter directly in Continue's provider settings for cost-optimized model routing. ([commit becda53](https://github.com/continuedev/continue/commit/becda53a17be7c8c8a254bc914ff92bb01ba8d9c))

### Coming Soon
- Streaming support
- Additional AI providers

---

## [1.0.0] - 2025-12

### Added
- Initial public release
- x402 v2 protocol support
- OpenAI models (GPT-4o, GPT-4o Mini, o1, o1-mini)
- Anthropic models (Claude Opus 4, Sonnet 4, Haiku 4.5)
- Google models (Gemini 2.5 Pro, Gemini 2.5 Flash)
- xAI models (Grok 4)
- DeepSeek models (V3, R1)
- Meta models (Llama 3.3 70B)
- Qwen models (Qwen 2.5 72B)
- Mistral models (Mistral Large)
- Python SDK (`blockrun-llm`)
- TypeScript SDK (`@blockrun/llm`)
- Base network support (USDC)
- CDP Facilitator integration

### Technical
- EIP-3009 TransferWithAuthorization for gasless payments
- EIP-712 typed data signing
- Automatic retry with payment on 402 response
- OpenAI-compatible Chat Completions API

---

## SDK Versions

### Python SDK (blockrun-llm)

#### [0.1.0] - 2025-12
- Initial release
- `LLMClient` with `chat()` and `chat_completion()` methods
- `AsyncLLMClient` for async usage
- x402 v2 protocol support
- Error handling with `APIError` and `PaymentError`

### TypeScript SDK (@blockrun/llm)

#### [0.1.0] - 2025-12
- Initial release
- `LLMClient` class with full TypeScript types
- `chat()` and `chatCompletion()` methods
- `listModels()` for available models
- x402 v2 protocol support
- Error handling with `APIError` and `PaymentError`

---

## Version Policy

BlockRun follows [Semantic Versioning](https://semver.org/):

- **MAJOR** - Breaking API changes
- **MINOR** - New features, backward compatible
- **PATCH** - Bug fixes, backward compatible

## Release Notes

For detailed release notes, see the GitHub releases page for each repository.
