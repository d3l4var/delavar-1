# Knowledge Graph Engine — Discovery and Alternatives

- Status: Proposed discovery plan
- Gate: G0 — not yet passed
- Related: 00-project-brief.md through 04-domain-contracts-and-verification.md; ../../DISCOVERY_REGISTER.md

## Problem hypothesis

Some datasets contain relationships that are awkward to answer with fixed joins or nested documents, especially when users need multi-hop traversal, provenance, or explainable paths.

**Hypothesis, not validated fact:** a small immutable graph/query core can make these relationships easier to inspect and transform for a specific dataset.

## Candidate user and first scenario

Candidate users: developers or analysts working with linked entities such as dependencies, assets, people/organizations, or knowledge records. These are candidate domains, not selected requirements. Identify an actual dataset, ownership/privacy constraints, expected query patterns, and update frequency before choosing a model.

## Standalone deliverable

An in-memory graph library/CLI that validates normalized triples, supports a deliberately small query surface (patterns, filters, joins, bounded traversal), preserves provenance, and imports/exports a documented interchange format. No database or graph server in the first release.

## Alternatives

| Alternative | Strength | Why build/why not |
|---|---|---|
| Relational database + recursive CTEs | Mature transactions, indexing, SQL ecosystem | Best when relationships and query paths are bounded and relational fit is adequate |
| RDF stores / SPARQL engines | Standards, semantics, mature graph tooling | Prefer when interoperability, RDF semantics, or standards compliance are required |
| Property-graph database / Cypher | Rich graph traversal and operational tooling | Prefer for large, shared, persistent, frequently queried graphs |
| In-memory graph libraries | Fast experimentation, simple deployment | Prefer if a library already meets the workload and provenance requirements |
| Custom immutable core | Control over data semantics and bounded functional API | Justified only by a specific learning/reuse goal or a demonstrated gap in alternatives |

## Differentiation test

Model the same representative dataset and query suite using the simplest credible baseline (for example SQLite recursive CTEs or an existing graph library) and the proposed core. Compare query expressiveness, implementation complexity, provenance preservation, memory, latency, and import/export correctness. Do not build a generic graph database.

## Feasibility spike

1. Obtain a small, license-compatible, representative fixture with documented provenance.
2. Define entity identity, predicate direction, literal datatypes/language tags, duplicate and conflict semantics.
3. Implement pattern matching and one bounded traversal with cycle detection.
4. Preserve source identifiers through import, transformation, and export.
5. Test malformed/oversized imports, partial-batch semantics, and traversal limits.
6. Compare query complexity and resource use with a relational or established graph baseline.

## Metrics and acceptance hypotheses

- All source assertions are either imported or rejected with a stable reason; no silent drops.
- Provenance survives the declared transformations and round-trip.
- Traversal respects depth, visited-node, and result-count limits.
- Query results are deterministic where the contract promises determinism.
- The selected use case demonstrates at least one query that is materially clearer or more useful than its baseline.

Dataset size, query latency, and memory thresholds remain open pending the actual fixture.

## Risks and constraints

Identity normalization and literal semantics are difficult to retrofit. A lightweight custom model must not be marketed as RDF-compatible unless it passes relevant conformance tests. Traversal can explode on high-degree graphs. Provenance may contain sensitive or licensed source data. Persistence and indexes should follow measured needs, not precede them.

## Open decisions

- What actual dataset and consuming workflow justify a graph model?
- Is RDF compatibility required, or is a deliberately smaller triple model acceptable?
- What is the baseline: SQL recursive queries, an existing library, or a graph database?
- How are duplicate and contradictory assertions represented?
- What is the minimum provenance contract?
- Is Clojure materially valuable for the core, and is Python ingestion actually required?
- What scale/query profile justifies persistence or indexing?

## G0 outcome

**Pending.** Do not add a storage engine or public query language until a representative dataset proves the need.
