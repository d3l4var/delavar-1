# Knowledge Graph Engine — Domain Contracts and Verification Specification

- Status: Proposed normative specification for G0 decisions; unresolved semantics are explicitly marked
- Gate: G0 pending

## 1. Core vocabulary

| Type | Meaning | Required invariant |
|---|---|---|
| Term | Entity identifier or literal value | Type and canonical identity are explicit |
| Subject | Assertion source term | Allowed term kinds defined by semantic profile |
| Predicate | Relationship identifier | Stable identity and direction |
| Object | Target term or literal | Literal datatype/language semantics explicit |
| Triple | Subject-predicate-object | Valid terms; no implicit coercion |
| ProvenanceRef | Source lineage pointer | Stable source and record identity |
| Assertion | Triple plus provenance/context | Multiple origins can be retained |
| Graph | Immutable collection of assertions | Duplicate/conflict semantics defined |
| Pattern | Partial triple with variables | Variable scope and binding semantics defined |
| Binding | Variable-to-term mapping | Type-safe and deterministic representation |
| QueryResult | Bindings plus lineage/status | Completeness and limit status explicit |

## 2. Term and identity contract (decision required)

Candidate term kinds:
- IRI-like absolute identifier, normalized under a documented policy;
- literal with lexical form, datatype IRI, and optional language tag;
- blank/local identifier only if the chosen use case requires scoped anonymous nodes.

Do not lowercase arbitrary identifiers or normalize Unicode without a domain-specific policy. Literal lexical equality and value equality are not interchangeable. Language tags and datatype identifiers require canonicalization rules. Record the original source lexical form where round-trip fidelity matters.

The project must decide whether to adopt RDF 1.1 term semantics or a narrower profile. A narrower profile must be named and must not claim RDF compatibility.

## 3. Assertion semantics

The model must distinguish:
- duplicate identical assertion;
- same triple asserted by multiple sources;
- contradictory assertion;
- explicit negative assertion (if supported);
- temporal/versioned assertion (deferred unless required).

Do not silently implement last-write-wins. Preserve multiple provenance references when the same assertion appears in more than one source. Conflict resolution belongs to an explicit policy layer, not graph construction.

## 4. Graph and immutability

Public graph operations return new logical values and do not mutate caller-owned values. Internal structural sharing is allowed. Equality, hashing, and serialization behavior must be documented. Whether the graph is a set of triples or a set of provenance-bearing assertions is an open decision; tests must reflect the selected semantics.

## 5. Query semantics

Initial query capabilities:
1. Match a triple pattern.
2. Join compatible bindings across patterns.
3. Filter using a documented finite operator set and typed comparisons.
4. Traverse a predicate or predicate set with explicit direction and limits.

Variable names are scoped to a query. Unbound variables, type mismatch, invalid filter, and unsupported operator are explicit errors. Ordering is unspecified unless a sort clause or stable ordering contract is provided. Query execution must not evaluate arbitrary code.

## 6. Traversal budget

Every traversal request must define or inherit:
- max_depth;
- max_visited;
- max_results;
- max_elapsed_ms;
- direction and allowed predicates.

Cycle detection is mandatory. The result indicates whether traversal completed or stopped due to a limit. Partial results must never be labelled complete.

## 7. Import contract

Input schema has a version, encoding, and record discriminator. Each record includes a triple and provenance reference or source context. Validation errors identify record index/source ID and stable code. Maximum bytes, record size, record count, and literal size are checked before expensive allocation. Atomicity is a selected policy: whole-input atomic or explicit batch-level partial acceptance; silent partial import is forbidden.

## 8. Export and provenance

Export preserves the selected term model and every retained provenance reference. Query results expose provenance references plus allowlisted metadata, not arbitrary source payloads. Round-trip tests verify that declared identity and lineage survive.

## 9. Error taxonomy

| Code family | Meaning | Retry? |
|---|---|---|
| INPUT_SYNTAX | Malformed/unsupported encoding or record | No, correct input |
| TERM_INVALID | Invalid term or identifier | No |
| ASSERTION_CONFLICT | Conflict under selected policy | Depends on explicit resolution |
| QUERY_INVALID | Invalid pattern/filter/operator | No |
| QUERY_LIMIT | Budget exhausted; result incomplete | Maybe with explicit larger budget |
| RESOURCE_LIMIT | Input/output/memory policy exceeded | Maybe with smaller input |
| IO_FAILURE | File or permission failure | Depends on cause |
| INTERNAL | Unexpected defect | No blind retry |

Error codes are stable API; human-readable messages may evolve. CLI exit codes are separately specified and tested.

## 10. Verification matrix

| Concern | Verification |
|---|---|
| Identity/normalization | Unicode, case, language, datatype, canonicalization fixtures |
| Immutability | Original graph unchanged after every operation |
| Duplicate/conflict | Same assertion, multiple sources, contradictory facts |
| Query | Golden match/join/filter fixtures and empty cases |
| Traversal | Cycles, high degree, all budget boundaries, incomplete status |
| Import | Invalid encoding, malformed/oversized records, truncation, duplicate IDs |
| Provenance | Multi-source merge, transform, query, export round-trip |
| Determinism | Repeat execution and cross-process fixture comparison |
| Security | Path traversal, resource exhaustion, hostile query, redaction |
| Performance | Fixture hash, graph shape, query mix, memory, latency distribution |

## 11. Release evidence

Each release records commit, engine/schema version, toolchain, OS/JDK, fixture hashes, test commands/results, dependency/license scan, and benchmark environment. No claim of standards conformance without the corresponding conformance suite.
