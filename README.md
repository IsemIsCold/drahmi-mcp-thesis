# The Drahmi MCP: An Architectural Analysis & Design Blueprint

**Author:** Ismail Faouzi
**Date:** July 2026
**Status:** Working papers (v1)

A set of independent working papers analysing the architecture of the **Drahmi
Model Context Protocol (MCP) server** — a financial-data aggregation server for
the Bourse de Casablanca (Casablanca Stock Exchange) — and proposing an
intent-driven *skill-finder* layer built on top of it.

---

## What this is (and is not)

This is an **independent, black-box analysis** by the author. It is written from
the *outside*, using only:

1. The **publicly observable tool surface** of the Drahmi MCP (tool names,
   descriptions, and input/output schemas exposed to any client that connects to
   the server), and
2. **General, well-documented MCP architecture patterns** as of 2026.

Everything else — internal data flow, the skill-finder routing layer, the token
model, and the roadmap — is the author's own **inference and design proposal**,
clearly labelled as such throughout.

> **This work does not reproduce Drahmi's source code, internal documentation,
> credentials, or any proprietary material.** Drahmi is a third-party service;
> this analysis is offered in the same spirit as any developer write-up of a
> public API. Where the papers describe internals, they describe what can be
> *inferred* from the interface, not confirmed facts. Claims are graded (see
> the evidence key below).

## Evidence key

Each substantive claim in these papers is tagged:

- **[OBSERVED]** — directly visible in the Drahmi MCP tool surface.
- **[INFERRED]** — deduced from the interface + standard MCP patterns; not confirmed.
- **[PROPOSED]** — the author's own design, not a claim about Drahmi as it exists.

## The papers

| # | Paper | Focus |
|---|-------|-------|
| 1 | [Black-Box Architectural Analysis of the Drahmi MCP](papers/01-drahmi-mcp-architecture-analysis.md) | The observable tool surface, a 7-cluster taxonomy, and an inferred layered architecture. |
| 2 | [Intent-Driven Skill Routing over a Financial MCP](papers/02-intent-driven-skill-finder.md) | A proposed NLU + 5-dimensional routing layer that maps user intent to Drahmi tool sequences. |
| 3 | [Token Economics & Deployment Strategy](papers/03-token-economics-and-deployment.md) | A token-cost model for MCP-backed skills and a phased deployment roadmap. |

## Provenance

These papers were synthesised by the author from a personal research corpus
(~18,000 lines across ten working documents, July 2026) covering the Drahmi MCP,
intent extraction, skill routing, skill chaining, and token optimisation. The
observed tool surface was captured as of **July 2026** and may change.

## Licence

Text and figures: [CC BY 4.0](LICENSE). You may share and adapt with attribution
to Ismail Faouzi.

## Disclaimer

Informational only. Nothing here is investment advice. "Drahmi" and any product
names are the property of their respective owners; this is an unaffiliated
third-party analysis.
