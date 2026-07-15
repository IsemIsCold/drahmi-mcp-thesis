# Intent-Driven Skill Routing over a Financial MCP

**Ismail Faouzi**
*Independent working paper — July 2026*

---

## Abstract

A raw MCP server exposes *tools*, not *tasks*. A user who asks "is Attijariwafa
overbought?" does not want a tool list — they want an answer assembled from the
right sequence of calls. This paper proposes a **skill-finder**: a routing layer
that sits between natural-language intent and the Drahmi tool surface analysed in
[Paper 1](01-drahmi-mcp-architecture-analysis.md). It comprises (a) an intent
extractor over seven financial intent classes, and (b) a five-dimensional scorer
that maps intent to a ranked set of *skills*, each of which is a fixed recipe of
Drahmi calls. This design is **[PROPOSED]** by the author; Drahmi itself is
unmodified.

## 1. Motivation

The gap between tools and tasks has three costs when unmanaged:

1. **Cognitive load** — the user must know which of 28 tools to invoke, in what order.
2. **Token waste** — loading all tool schemas for every query (Paper 3).
3. **Inconsistency** — the same question answered via different call sequences
   on different days.

A skill-finder closes the gap by making *intent* the interface and *skills* the
unit of reuse.

## 2. Architecture [PROPOSED]

```
user query
   │
   ▼
[ Intent Extractor ]  →  intent class + asset class + time horizon + confidence
   │
   ▼
[ Skill-Finder (5-D scorer) ]  →  ranked skills + routing decision
   │
   ▼
[ Skill ]  →  ordered Drahmi tool calls  →  synthesis
```

The layer is *stateless per query* but can cache results (Paper 3, §caching).

## 3. Intent extraction

### 3.1 The seven intent classes

| Class | Trigger (examples) | Typical Drahmi entry |
|-------|--------------------|----------------------|
| `SCREEN` | "find cheap dividend stocks" | `list_stocks` + `get_fundamentals` |
| `SIGNAL` | "is IAM overbought?" | `get_technicals`, `get_signals` |
| `VALUE` | "is BCP fairly valued?" | `get_fundamentals`, `get_financials_summary` |
| `PORTFOLIO` | "how is my portfolio doing?" | `portfolio_summary`, `get_performance`, `get_risk` |
| `COMPARE` | "ATW vs BCP" | `get_stock` ×2 + diff |
| `INCOME` | "best dividend yields" | `get_dividends`, `get_fundamentals` |
| `MARKET` | "how's the market today?" | `market_overview`, `market_status`, movers |

### 3.2 Scoring

Intent is scored by **keyword-weighted matching** with heuristic refinement:

```
score(class) = Σ  w(term) · present(term, query)
               + heuristic_adjustments(query)
confidence   = softmax_normalise(scores)   # 0–100%
```

Two auxiliary signals ride alongside the class:

- **Asset-class inference** — dividend / value / growth / crypto / index, from
  lexical cues.
- **Time-horizon inference** — short / medium / long, from words like "today",
  "this quarter", "retirement".

These sharpen routing when two intent classes tie (e.g. `SCREEN` + dividend
asset-class → the income-oriented screener).

## 4. Five-dimensional skill routing

Each candidate skill carries a profile scored on five axes:

1. **Intent match** — does the skill serve this intent class?
2. **Asset-class fit** — dividend/value/growth/crypto/index specialisation.
3. **Time-horizon fit** — intraday vs. long-run.
4. **Expertise level** — beginner-safe vs. analyst-grade output.
5. **Use-case fit** — screening / monitoring / deep-dive / comparison.

The composite score (author's model: a ~68-point scale) maps to one of four
**routing decisions**:

| Decision | Condition | Behaviour |
|----------|-----------|-----------|
| `AUTO_INVOKE` | top score high, margin clear | run the skill silently |
| `CONFIRM` | high score, thin margin | "I'll run the X analysis — ok?" |
| `CHOOSE` | 2–3 close candidates | present a short menu |
| `CLARIFY` | all scores low | ask a disambiguating question |

This graded response is the safety valve: the system only acts autonomously when
both *confidence* and *margin* are high.

## 5. Four MVP skills [PROPOSED]

Built on Drahmi clusters from Paper 1:

1. **Stock Screener** — `list_stocks` → `search_stocks` → `get_fundamentals`.
2. **Technical Analysis** — `get_technicals` + `get_signals` + `get_stock_history`.
3. **Fundamental Analysis** — `get_fundamentals` + `get_financials_summary` + `get_dividends`.
4. **Portfolio Analytics** — `portfolio_summary` + `get_performance` + `get_risk`.

Each is a *fixed recipe*: deterministic call order, defined synthesis, known
token budget (Paper 3).

## 6. Skill chaining

Skills compose when one's output is another's input. Four canonical chains:

- **Screen → Value** — screen a universe, then deep-value the survivors.
- **Technical → Portfolio** — signal check across current holdings.
- **Market → Equity → Compliance** — market context, then a name, then a
  Sharia-compliance gate via `get_sharia_compliance`.
- **Income → Forecast** — dividend screen feeding a forward-income projection.

Chaining uses an **auto-offer** rule: after a skill completes, if the
next-step confidence exceeds a threshold (author's model: ~60%), the system
*offers* (never silently runs) the continuation.

## 7. Why route, rather than let the model free-call

Free tool-calling works, but a routing layer buys **determinism, token
predictability, and auditability**: every answer traces to a named skill with a
known recipe. For a financial assistant — where "why did you recommend this?" is
a first-class question — that traceability is the point.

## 8. Status and limitations

This layer is a **design and prototype**, not a deployed Drahmi feature. The
scoring weights, the 68-point scale, and the confidence thresholds are the
author's proposed defaults and require empirical tuning against a real query log
(a 50+ query test set and 30+ routing scenarios were drafted for exactly this).
Drahmi is treated as an unmodified dependency throughout.

---
*Independent design by Ismail Faouzi. Skill-finder layer is PROPOSED, not a
Drahmi feature. Informational only; not investment advice.*
