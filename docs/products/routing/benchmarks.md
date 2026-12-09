---
title: Routing Benchmarks
description: What the router claims, how to check each claim, and the measurements behind the policy — including the ones that do not clear.
---

# Routing Benchmarks

What can you check about the router, and what has been measured? This page
answers both, and says what the evidence does not support.

## What we claim

Four properties of [router-core](https://github.com/BlockRunAI/router-core), the
engine that makes the decision for ClawRouter, the SDKs, Franklin and
ClawRouter-Hermes. Each one is enforced in code or CI:

| Property | What it means | Check it |
|---|---|---|
| **Fails closed** | Tools, vision, context window, output length and structured output are filtered before any scoring. If no model qualifies, the decision shows it instead of inventing a substitute. | router-core, stage 2 (hard eligibility) |
| **Sub-millisecond** | No model call and no network call to decide. | `node scripts/bench-route.mjs` in router-core |
| **Deterministic** | Same request and same config, same model, in every product and in both SDK languages. | the 88-request decision snapshot that fails router-core's CI when a pick moves |
| **Reason attached** | Every decision carries its tier, task type, confidence, ranked candidates and a plain-text reason. | `x-clawrouter-*` response headers; `routing.reasoning` in the SDKs |

The cost of a decision, from router-core's README (Node 22.14.0, Apple M3,
2026-12-07, the 88 requests the decision snapshot pins, prompts up to 56 KB):

| Regime | Per decision |
|---|---|
| Warm | mean **0.049 ms**, p50 0.043 ms, p99 0.14 ms |
| Warm, one 389 KB prompt | mean 0.15 ms, p99 0.24 ms |
| First decision in a process (once) | about 37 ms, mostly compiling the keyword matchers |

## What we don't claim

That the router picks better models than you would, or that it saves a fixed
percentage against pinning a flagship. The measurements below do not support
either, and we stopped publishing a savings figure for the router on
2026-12-08 for that reason.

The metric we publish is **cost per successful task**: what it cost to get a
task done, counting the attempts that failed. Its public, reproducible home is
[CostToSolve](https://github.com/BlockRunAI/CostToSolve) — pinned public agent
tasks, adapters, validators and scoring code. Each published result carries its
run id.

## What has been measured

Two experiments stand behind the current policy. V3.5, which ClawRouter ships
today, is a catalog refresh of V3.4 on the same scorer and weights.

### The V3.4 release gate — a fixture corpus

2026-07-22, artifact `benchmark-router-v3.4-locale-guard-2026-07-22`: a 62-task
fixture corpus (structured output, code, reasoning, long context, risk,
international, tool-agent and vision), run three times in randomized order for
186 paired outcomes against the previous policy.

| Metric | Point | 95% interval | Gate |
|---|---:|---:|---|
| Task success difference | +3.23 points | +0.54 to +6.45 | pass |
| p95 latency ratio | 0.965x | 0.879x to 1.000x | pass |

A fixture-corpus result, not a claim about production traffic.

### The three-arm agent checkpoint

Experiment `EVO-B5E8-3ARM-300-001`, 100 valid task triples, closed 2026-08-05.
Three public benchmark families, run through one host framework with their own
validators, three arms per task — the previous rules router, this
constraint-first router and a pinned flagship — sharing a frozen model catalog,
pricing snapshot, tool surface and scorer:

| Source family | Share of strict cohort | What it measures |
|---|---:|---|
| τ-bench family | 55% | Stateful tool use under domain policies |
| BrowseComp | 25% | Multi-hop web research ending in an exact answer |
| Terminal-Bench | 20% | End-to-end terminal and repository work |

Verified task success was **49%** for the previous rules router, **57%** for
this router and **67%** for the pinned flagship. Normalized cost per successful
task went from $0.1406 to $0.1315 against the previous router.

And the limits, because a benchmark that only publishes wins is not evidence:
the paired 95% interval on the quality gain is **−1.9 to +15.5 points** and
crosses zero, so the router is *not* shown to be better; it trails the flagship
by 10 points (95% interval −19 to −1); p95 session latency regressed from 464 s
to 706 s. The scorecard records `releaseEligible: false`. Its task pool
included held-out tasks, so it cannot be rerun from the public corpus. Method,
figures and the four failure classes are in the
[constraint-first router report](https://blockrun.ai/signal/router-v3-4-constraint-first-auto-routing)
(its URL says v3-4; every number in it is from this checkpoint).

## Per-model latency is a dated snapshot

ClawRouter's repo also carries a gateway latency run — every model at the time,
two coding prompts each, 256 max tokens, non-streaming, measured end-to-end
through payment verification. It is dated **March 16, 2026**, deliberately not
refreshed, and should be read as a measurement of that day rather than a current
ranking: Grok 4 Fast answered in 1,143 ms while GPT-5.4 took 6,213 ms for the
same request. The write-up is
[LLM Router Benchmark: 39 models](https://github.com/BlockRunAI/ClawRouter/blob/main/docs/llm-router-benchmark-46-models-sub-1ms-routing.md);
for current per-model latency, p95, uptime and error rate, use the
[Observatory](https://blockrun.ai/observatory), which is also the feed
router-core's `speed` and `reliability` terms are designed to consume.

## Related

- [ClawRouter](/docs/products/routing/clawrouter) — how constraints pick a model
- [router-core](https://github.com/BlockRunAI/router-core) — the shared routing
  engine, its benchmark method and the decision-snapshot corpus
- [CostToSolve](https://github.com/BlockRunAI/CostToSolve) — the public,
  reproducible benchmark, scored as cost per successful task
- [Pricing](/docs/products/intelligence/pricing) — per-model rates and the
  per-request fee
