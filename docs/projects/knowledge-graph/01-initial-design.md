# Knowledge Graph Engine — Initial Architecture and Design

- Status: Proposed architecture; decisions marked provisional are not implementation approvals
- Gate: G0 pending
- Related: brief, contracts, discovery, development plan, runbook

## 1. Context and quality attributes

The engine transforms external relationship records into a validated immutable graph, executes bounded queries, and returns results with lineage. Primary quality attributes: semantic correctness, reproducibility, explainability, bounded resource use, portability, and a small operational footprint.

## 2. System boundary

External dataset / adapter → parser → validation and normalization → immutable graph value → query planner/evaluator → provenance-aware result → CLI renderer/export.

Python, if required, remains an adapter/orchestration layer. The core must not depend on Python objects or Python runtime state. A CLI/JSONL contract is the default process boundary.

## 3. Component responsibilities

| Component | Responsibility | Must not do |
|---|---|---|
| Source adapter | Read source and attach source-record identity | Rewrite graph semantics |
| Parser | Decode JSONL/CSV and report syntax errors | Accept unbounded records |
| Validator | Validate terms, triples, provenance, limits | Silently coerce invalid terms |
| Normalizer | Apply documented canonicalization | Merge distinct identities implicitly |
| Graph value | Immutable collection/indexes justified by workload | Perform I/O or mutate global state |
| Query evaluator | Match patterns, joins, bounded traversal | Ignore resource budgets |
| Provenance resolver | Link results to source assertions | Expose restricted source payloads |
| CLI | Parse options, call core, render stable output | Contain domain logic |

## 4. Domain model (provisional)

- Term: IRI-like identifier, literal with datatype/language metadata, and optionally a blank/local identifier if the selected domain needs it.
- Triple: subject, predicate, object; subject/predicate restrictions depend on the accepted semantic profile.
- Assertion: triple plus one or more provenance references and optional source metadata.
- Graph: immutable set/multiset semantics to be finalized; indexes are implementation details.
- Pattern: optional subject/predicate/object constraints.
- Query: validated composition of patterns, filters, and bounded traversal.
- Result: bindings plus provenance references, completeness/limit status, and stable diagnostics.

Do not use plain strings for every term without a documented escaping and identity policy. Distinguish an absent value from an explicit negative assertion. Do not model contradictions as overwrite-by-last-write.

## 5. Data flow and functional core

Parsing and I/O are effectful shell operations. Normalization, validation decisions, graph construction, query evaluation, and result shaping should be pure functions over explicit inputs. The immutable graph is passed into operations; no hidden mutable global graph is permitted.

Potential indexes (subject, predicate, object combinations) are internal optimizations. Add them only after profiling and verify that indexed and reference evaluators return equivalent results.

## 6. Query execution

Initial query surface:
- Triple pattern matching with variable bindings.
- Conjunctive pattern joins.
- Explicit filters over supported term types.
- Bounded traversal with cycle detection and declared direction.

No arbitrary user-supplied code or unbounded recursion. Query validation computes or checks an execution budget before evaluation. Every traversal has maximum depth, visited nodes, returned results, and elapsed time. Limit exhaustion is an explicit incomplete/limit outcome, not a successful complete result.

## 7. Provenance model

Each imported assertion retains source dataset ID, source record ID, import batch/version, and optional source location. Avoid copying entire source rows into every result. Results refer to provenance identifiers and expose only allowlisted metadata. Merges preserve multiple origins.

## 8. Import and export

JSONL is the initial candidate interchange format because it streams naturally and preserves record boundaries. Define UTF-8, maximum line/record size, schema version, and error policy. Import validates before publishing a graph value. Atomicity boundary (whole file or batch) remains an open decision; partial acceptance must be explicitly reported if chosen. Export preserves term and provenance semantics.

## 9. Errors and deterministic behavior

Use stable error codes and structured fields (record number/source ID, field, reason). Separate malformed input, semantic invalidity, unsupported query, conflict, resource limit, I/O failure, and internal defect. Do not expose stack traces or source secrets in normal CLI output. Define stable ordering only where the public contract promises it.

## 10. Security and reliability

Treat datasets and query documents as untrusted. Enforce file/record limits, traversal budgets, timeouts, and output caps. Avoid arbitrary code evaluation. Prevent path traversal in output paths; use atomic file replacement where applicable. Redact sensitive provenance fields. No network fetching in the core.

## 11. Deployment model

Initial target is a local CLI/library. No service deployment, database, broker, container requirement, or multi-user authorization layer is assumed. Package/runtime selection and supported OS/JDK matrix are G0/G1 decisions.

## 12. Architecture decisions

Record durable choices in 06-decision-log.md. Initial unresolved decisions: term semantics, graph set/multiset model, RDF compatibility, import atomicity, query ordering, indexes, persistence, and Python boundary. A change to public semantics requires an ADR and migration/compatibility assessment.
