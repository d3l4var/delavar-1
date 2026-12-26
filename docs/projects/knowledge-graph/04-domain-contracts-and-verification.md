# Knowledge Graph Engine — Domain Contracts and Verification

- Status: Proposed technical specification
- Related: 00-project-brief.md through 03-operations-runbook.md
- Initial model is in-memory and immutable; persistence is not assumed.

## Domain model

| Concept | Responsibility | Invariant |
|---|---|---|
| Node | Identifiable graph entity | Identity normalization is explicit |
| Predicate | Relationship type | Stable identifier and documented direction |
| Triple | Subject-predicate-object assertion | Subject and predicate satisfy domain constraints |
| Graph | Immutable set of triples | Duplicate and conflict semantics are defined |
| Provenance | Origin and context of assertion | Source identity is retained where required |
| Query | Declarative graph selection | Bounded and validated before execution |
| Traversal | Multi-hop exploration | Depth, visited set, and result count are bounded |

## Data semantics
Define identity rules, literal types, language tags, normalization, duplicate handling, and conflicting assertion policy before implementation. Distinguish an absent fact from an explicit negative assertion. Preserve provenance through import, transformation, query, and export. Never silently discard source identity when merging datasets.

## Query contract
The first query surface should be deliberately small: pattern matching, filtering, joins, and bounded traversal. Define deterministic ordering only where the API promises it. A traversal must specify maximum depth, maximum visited nodes, maximum results, and cycle behavior. Exceeding a limit returns an explicit limit outcome rather than an apparently complete result.

## Import/export boundary
Validate format, encoding, record shape, identifiers, literal values, and size before ingestion. Report rejected records with stable error categories and source location where possible. Import should be atomic per documented batch boundary or explicitly report partial acceptance. Export must preserve declared identity and provenance semantics.

## Failure taxonomy
Malformed input, invalid identifier/literal, conflicting assertion, unsupported query, traversal limit, resource exhaustion, and internal failure are distinct outcomes.

## Verification matrix

| Area | Required evidence |
|---|---|
| Model invariants | Property tests for triples, identity, immutability |
| Normalization | Unicode, language tag, datatype and canonicalization fixtures |
| Query | Golden query fixtures, joins, empty and ambiguous results |
| Traversal | Cycles, high-degree nodes, depth/result/visited limits |
| Import | Malformed, oversized, duplicate, partial and invalid records |
| Provenance | Round-trip and transformation preserve source lineage |
| Determinism | Same graph/query/version yields same documented result |
| Performance | Dataset size, degree distribution, memory, latency and query shape recorded |

## Release evidence
Record runtime/compiler version, dataset fixture hashes, query suite version, tested commit, platform, memory profile, and reproducible commands/results.

## Open decisions
Identifier and literal model; RDF compatibility versus intentionally smaller graph model; duplicate/conflict semantics; import atomicity; query language and deterministic ordering; whether persistence is justified by measured workload.
