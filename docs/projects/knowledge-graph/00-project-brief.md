# Knowledge Graph Engine — Project Brief

- Document status: Approved as a discovery/requirements baseline; implementation scope remains gated
- Project status: G0 pending
- Priority: 1
- Candidate core: Clojure/JVM; candidate ingestion/orchestration: Python
- Last reviewed: 2026-12-26

## 1. Executive definition

Build a small, independently useful knowledge-graph library and command-line tool for validating, importing, querying, and traversing relationship data while retaining source provenance. The first release is an in-memory engine with a deliberately bounded query surface. It is not a graph database, RDF platform, distributed service, or general-purpose semantic-web implementation.

## 2. Problem statement and validation status

Multi-hop relationships, source lineage, and repeated relationship queries can be awkward to express in nested documents or fixed relational joins. An immutable graph core may make these operations easier to reason about and test.

This is a problem hypothesis, not a validated customer requirement. The first consuming workflow, dataset, query catalogue, and baseline must be identified before implementation is authorized.

## 3. Intended users and outcomes

Candidate users are developers or analysts who need to inspect linked records, dependencies, assets, or knowledge entities. No persona is considered validated yet.

Expected user outcomes:
- Import a documented dataset without silent record loss.
- Query relationships with predictable, bounded execution.
- Explain why an assertion exists by inspecting provenance.
- Reproduce a query result from a versioned dataset and engine version.
- Use the engine locally without operating a database server.

## 4. Product scope

### Candidate first-release capabilities
- Typed graph terms and validated subject-predicate-object assertions.
- Immutable graph values and deterministic normalization.
- Pattern matching, filtering, joins, and bounded multi-hop traversal.
- Provenance retention from source record through query result.
- JSON Lines interchange initially; CSV only when the chosen dataset requires it.
- CLI commands for validation, import, query, and diagnostics.
- Resource limits and actionable structured errors.

### Explicit non-goals
- Distributed graph computation, graph server, hosted multi-tenant service.
- Persistent database, indexing subsystem, or transaction manager before evidence.
- Full SPARQL implementation or claims of RDF conformance without tests.
- Inference/rule engine, ontology reasoner, embeddings, vector search.
- GUI, authentication service, plugin system, or multi-language runtime bridge by default.

## 5. Product principles

1. Correct semantics before optimization.
2. Provenance is first-class and is never silently discarded.
3. Immutable values and pure transformations form the core API.
4. Every potentially expanding operation has explicit limits.
5. The simplest adequate alternative wins; custom code must justify its maintenance.
6. Import errors are visible, categorized, and attributable to source records.

## 6. Candidate technology and boundary

Clojure is the preferred learning candidate for immutable data transformations and functional query composition. Python may be used for existing ingestion workflows. The initial interop preference is a versioned JSONL/CLI boundary, not a direct Python↔JVM bridge. Reconsider a bridge only if measured workflow friction justifies it.

Technology approval is conditional on toolchain support, library maintenance, packaging, security, and a successful feasibility spike.

## 7. Success measures (thresholds remain open)

- No silent loss: every input record is accepted or rejected with a stable reason.
- Provenance survives all declared transformations and export round-trips.
- Identical graph/query/engine versions produce identical results where determinism is promised.
- Traversal respects depth, visited-node, result, and time limits.
- A real query is materially clearer or more useful than the selected baseline.
- Memory and latency are measured on a representative fixture; numeric targets are set only after fixture selection.

## 8. Constraints and risks

Identity and literal normalization are expensive to change later. RDF compatibility, contradiction semantics, source licensing/privacy, high-degree traversal, and input amplification require explicit decisions. Avoid collecting personal or confidential source data in fixtures unless approved and minimized.

## 9. Acceptance and governance

G0 passes only after a real dataset/consumer/query catalogue, licensing/privacy review, baseline comparison, semantic decisions, reproducible spike, and measurable success thresholds are recorded. G1 implementation scope then requires a reviewed brief and ADRs for public-contract decisions.

## 10. Open decisions

- First dataset, owner, consumer, update frequency, and representative query set.
- RDF-compatible term model versus a smaller domain-specific triple model.
- Duplicate, conflicting, negative, and temporal assertion semantics.
- Import atomicity and source-lineage granularity.
- Clojure packaging/runtime support and the need for Python at all.
- Initial scale and success thresholds.
