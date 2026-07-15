# Token Economics & Deployment Strategy for MCP-Backed Financial Skills

**Ismail Faouzi**
*Independent working paper — July 2026*

---

## Abstract

Every tool schema an agent loads costs context tokens before a single query
runs. For a 28-tool server like Drahmi ([Paper 1](01-drahmi-mcp-architecture-analysis.md)),
naive "load everything" behaviour is the dominant, avoidable cost. This paper
presents a token-cost model for the skill layer of
[Paper 2](02-intent-driven-skill-finder.md), five optimisation tactics that the
author's research estimates reduce per-skill cost by ~59–68%, and a phased
deployment roadmap. Cost figures are the author's **[PROPOSED]** estimates from a
baseline model, not measured production numbers.

## 1. Where the tokens go

For an MCP-backed skill, context cost decomposes as:

```
cost = tool_schemas_loaded
     + system/skill_prompt
     + query + intermediate tool results
     + synthesis
```

The **first term dominates** when all tools load eagerly. Drahmi's 28 schemas,
loaded for a question that needs three of them, is ~90% waste on that axis.

## 2. Baseline vs. optimised [PROPOSED estimates]

The author's cost model (baseline vs. optimised, per skill invocation):

| Skill | Baseline | Optimised | Saving |
|-------|----------|-----------|--------|
| Stock Screener | ~8.5k | ~3.5k | ~59% |
| Technical Analysis | ~8.5k | ~4.5k | ~47% |
| Fundamental Analysis | ~8.5k | ~5.5k | ~35% |
| Portfolio Analytics | ~8.5k | ~6.0k | ~29% |
| **Blended target** | **~8.5k** | **~4.2k** | **~59%** |

> These are **modelled** figures from a baseline assumption of ~8.5k tokens for
> an eager, unoptimised skill, not instrumented measurements. They are useful as
> *relative* guidance and design targets; absolute values must be validated with
> a real token counter before being quoted as fact.

## 3. Five optimisation tactics

| Tactic | Mechanism | Est. saving |
|--------|-----------|-------------|
| **Lazy-loading** | load a tool subset only when a financial intent is detected | ~22% |
| **Tool subsetting** | each skill declares only the tools its recipe uses | ~18% |
| **Pagination / sampling** | cap rows from `list_stocks` / history endpoints | ~12% |
| **Verbosity reduction** | request compact fields; drop unused facets | ~8% |
| **Memoisation** | cache discovery results (`list_indices`, `list_sectors`) within a session | ~5% |

Lazy-loading and tool-subsetting are the heavy hitters, and they compose
naturally with the skill-finder: the router *already knows* which skill (and thus
which tool subset) a query needs, so it can load exactly that subset. The routing
layer pays for itself in tokens.

### 3.1 Interaction with Drahmi's discover-before-query contract

Memoisation is especially cheap here because Drahmi *forces* discovery calls
(Paper 1, §4.2). Those results — the index list, sector codes, ticker
resolutions — are stable within a session, so caching them removes repeated
round-trips at near-zero risk of staleness.

## 4. Latency

The target is **< 3 s per skill**. The lever is Drahmi's inferred async pattern:
heavy or multi-name queries fan out and are polled, rather than blocking a
serial call chain. For the four MVP skills, whose recipes are 3–4 calls, serial
execution is already within budget; async matters most for `SCREEN` over a large
universe and for chained workflows.

## 5. Deployment roadmap [PROPOSED]

A phased rollout, MVP first:

- **Weeks 1–3 — MVP.** Ship the four skills of Paper 2 with the intent extractor
  and 5-D router. Instrument real token cost and latency; replace the modelled
  numbers in §2 with measured ones. Pilot with 5–10 users.
- **Weeks 4–5 — Options/derivatives.** Add a MarketXLS bridge for Greeks and
  spreads (cross-MCP; not Drahmi-native).
- **Weeks 6–7 — Macro / fixed income.** Add an LSEG bridge for rates/FX/macro.
- **Weeks 8–9 — Crypto & forecasting.** Add an altFINS bridge and a long-horizon
  forecasting skill.

Each phase gates on success metrics (routing accuracy, token budget held, latency
< 3 s, pilot satisfaction) before the next begins.

## 6. Validation plan

The estimates in this paper are hypotheses. To confirm them the author's research
drafted: a 50+ query intent-extraction test set (8 categories), 30+ routing
scenarios, per-skill token-measurement protocols, latency benchmarks, and a
5–10 user pilot scorecard. **No figure in §2 should be cited as measured until
that harness has run.**

## 7. Conclusion

The cost of an MCP-backed financial assistant is governed less by the queries
than by *how much of the tool surface is in context when they run*. A
skill-finder that loads exactly the needed subset turns a 28-tool server from a
fixed per-query tax into a pay-for-what-you-use system — the author's model puts
the blended saving near 59%, pending measurement. Combined with Drahmi's
discovery-gated, cache-friendly contract, the path from raw MCP to an efficient,
auditable assistant is short.

---
*Independent analysis by Ismail Faouzi. Cost/latency figures are modelled
estimates (PROPOSED), not measured production data. Informational only; not
investment advice.*
