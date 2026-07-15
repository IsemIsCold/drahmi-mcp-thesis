# A Black-Box Architectural Analysis of the Drahmi Financial-Data MCP Server

**Ismail Faouzi**
*Independent working paper — July 2026*

---

## Abstract

Drahmi is a Model Context Protocol (MCP) server that exposes market data for the
Bourse de Casablanca (Casablanca Stock Exchange) to AI agents. This paper
characterises Drahmi's architecture strictly from its **observable interface** —
the set of tools, descriptions, and schemas any connecting client can see — and
reconstructs a plausible internal architecture from those observations combined
with standard 2026 MCP design patterns. We catalogue the observed tool surface
(28 first-party tools as of July 2026), organise it into a seven-cluster
functional taxonomy, and infer a four-layer server design. Throughout, claims are
graded **[OBSERVED]**, **[INFERRED]**, or **[PROPOSED]** so that inference is
never mistaken for confirmed internal fact.

## 1. Scope and method

This is a **black-box study**. The author has no access to Drahmi's source,
internal documentation, or infrastructure. The evidence base is:

- The **tool manifest** Drahmi advertises over MCP: names, human-readable
  descriptions, and parameter schemas. [OBSERVED]
- The **behavioural contract** stated in those descriptions — e.g. that data is
  delayed ~15 minutes, that index/sector/ticker codes must be discovered before
  use, and that the service is explicitly informational, not advice. [OBSERVED]
- **General MCP architecture** as standardised by 2026 (JSON-RPC 2.0 transport,
  tool/resource manifesting, discovery-driven configuration). [INFERRED context]

Anything about Drahmi's *internal* implementation is therefore an inference, and
is labelled as such.

## 2. The observable tool surface [OBSERVED]

As of July 2026 the Drahmi MCP advertises **28 first-party tools**, all prefixed
`drahmi_`. Grouping them by the noun/verb in their descriptions yields a clean
functional taxonomy:

### Cluster A — Market discovery (6)
`drahmi_list_stocks`, `drahmi_search_stocks`, `drahmi_list_indices`,
`drahmi_list_sectors`, `drahmi_market_overview`, `drahmi_market_status`.

These are the **entry points**. Their descriptions enforce a *discover-before-query*
contract: index codes come from `list_indices`, sector codes from `list_sectors`,
tickers from `search_stocks`. Passing an un-discovered code returns an error.
This is a deliberate design choice (§4.2).

### Cluster B — Asset analysis (9)
`drahmi_get_stock`, `drahmi_get_stock_history`, `drahmi_get_technicals`,
`drahmi_get_fundamentals`, `drahmi_get_financials_summary`, `drahmi_get_signals`,
`drahmi_get_dividends`, `drahmi_get_ownership`, `drahmi_get_liquidity`.

All are keyed on a single `ticker`. `get_stock` returns the composite profile
(price, market cap, P/E, dividend yield, 52-week range, beta, volume, ISIN,
sector); the rest are **facet endpoints** that deepen one dimension.

### Cluster C — Index & market movement (6)
`drahmi_get_index`, `drahmi_get_index_history`, `drahmi_market_gainers`,
`drahmi_market_losers`, `drahmi_market_most_active`, `drahmi_get_market_analysis`.

### Cluster D — Performance & risk (2)
`drahmi_get_performance`, `drahmi_get_risk` (returns, Sharpe, volatility, beta,
VaR-type metrics).

### Cluster E — Portfolio (1)
`drahmi_portfolio_summary` (holdings, allocation, aggregate performance).

### Cluster F — News & social (3)
`drahmi_get_news`, `drahmi_get_stock_news`, `drahmi_get_stock_comments`.

### Cluster G — Compliance (1)
`drahmi_get_sharia_compliance` — Islamic-finance screening, a notable
regional-market feature.

> **Note on tool count.** The author's prior research modelled a *40-tool*
> surface. That figure [PROPOSED] folds in **cross-MCP integrations** the author
> proposes (a Supermetrics-style `data_query`/`field_discovery` async engine, and
> MarketXLS/LSEG/altFINS bridges — see Paper 2/3). The **28** here is the
> confirmed first-party surface [OBSERVED]; the gap is exactly the set of
> *proposed* extensions, and the two must not be conflated.

## 3. Behavioural contract [OBSERVED]

Three properties are stated directly in the tool descriptions:

1. **Freshness:** quotes and indices are delayed ~15 minutes.
2. **Discovery-gated codes:** exact, case-sensitive index/sector codes and
   tickers must be obtained from the `list_*`/`search_*` tools first.
3. **Advisory boundary:** output is informational; the service does not give
   personalised investment advice.

These are not implementation details — they are the *public contract*, and any
client (including the author's downstream L'BorsaBot project) must honour them.

## 4. Inferred internal architecture [INFERRED]

From the surface + standard MCP practice, a four-layer design is the most
parsimonious explanation of the observed behaviour.

```
┌──────────────────────────────────────────────┐
│  AI agent / client (tool consumer)            │
└───────────────────┬──────────────────────────┘
                    │ JSON-RPC 2.0 (stdio / Streamable HTTP)
┌───────────────────▼──────────────────────────┐
│  L1  MCP protocol layer                       │
│      tool manifest · schema validation ·      │
│      error surfacing (unknown-code errors)    │
└───────────────────┬──────────────────────────┘
┌───────────────────▼──────────────────────────┐
│  L2  Business-logic / adapter layer           │
│      discovery gating · ticker→ISIN mapping · │
│      facet composition · advisory guardrail   │
└───────────────────┬──────────────────────────┘
┌───────────────────▼──────────────────────────┐
│  L3  Aggregation & cache layer                │
│      ~15-min delayed snapshot · OHLCV archive │
│      · news ingestion & (imperfect) tagging   │
└───────────────────┬──────────────────────────┘
┌───────────────────▼──────────────────────────┐
│  L4  Upstream sources                         │
│      exchange feed · fundamentals DB · newswire│
└──────────────────────────────────────────────┘
```

**Why this shape is inferable:**

- **L1** is mandated by MCP itself. [INFERRED-strong]
- **L2 discovery gating** must exist *somewhere* because un-discovered codes
  raise errors rather than silently returning empty results. [INFERRED from OBSERVED behaviour]
- **L3 caching** is implied by the uniform ~15-minute delay across otherwise
  independent endpoints — a single shared snapshot cadence, not per-call
  fetching. [INFERRED]
- **L4 multiplicity** is implied by the breadth of data types (quotes,
  fundamentals, ownership, news, compliance) that no single upstream feed
  typically provides. [INFERRED]

### 4.1 A known data-quality signal [OBSERVED, downstream]

In the author's downstream use (automated MASI briefings), Drahmi's news
endpoints were observed to return generic/international wire stories mis-tagged
with Moroccan tickers, requiring aggressive client-side filtering. This is
consistent with an **L3 ingestion tagger** that over-associates stories to
tickers — a concrete, testable hypothesis about the aggregation layer, surfaced
purely from output behaviour.

### 4.2 The discover-before-query pattern [INFERRED design rationale]

Gating queries behind discovery calls trades one extra round-trip for three
benefits: it keeps client-side code from hardcoding volatile symbol tables, it
lets the server evolve its universe without breaking clients, and it bounds the
error surface to a single, legible failure mode. This mirrors the Supermetrics
family's *source → account → field → query* discipline and is, in the author's
assessment, the single most important structural choice in Drahmi's design.

## 5. Limitations

This analysis cannot see: the real upstream vendors, the true cache/storage
engine, auth/rate-limiting internals, or whether the layer boundaries drawn here
correspond to actual process/service boundaries. The four-layer model is a
*useful reconstruction*, not a claim about Drahmi's codebase. All **[INFERRED]**
items should be read as hypotheses a maintainer could confirm or refute.

## 6. Conclusion

Drahmi presents a disciplined, discovery-gated financial-data surface: 28
first-party tools in seven coherent clusters, a clear public contract (delay,
discovery, advisory boundary), and behaviour consistent with a conventional
four-layer MCP server over a shared delayed-snapshot cache. The interface is
clean enough to build higher-order tooling on — which is the subject of
[Paper 2](02-intent-driven-skill-finder.md).

---
*Independent analysis by Ismail Faouzi. Unaffiliated with Drahmi. Informational
only; not investment advice. Evidence graded OBSERVED / INFERRED / PROPOSED.*
