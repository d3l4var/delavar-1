# Knowledge Graph Engine — Discovery, Alternatives, and G0 Decision

- Status: Active discovery plan
- Gate: G0 pending
- Priority: 1
- Review date: 2026-12-26

## 1. Hypothesis

A specific consumer needs multi-hop relationship queries and provenance that are awkward or costly in its current representation. An immutable graph library may improve clarity and reproducibility. This remains unvalidated.

## 2. Required discovery packet

Before implementation, attach:
- Dataset owner, origin, license, privacy classification, retention rules, refresh cadence.
- Dataset dimensions: nodes/entities, assertions, degree distribution, literal sizes, update rate.
- At least 10 representative queries (or a justified smaller catalogue), expected outputs, and query frequency.
- One primary consuming workflow and the cost of the current approach.
- A sanitized, versioned fixture with checksum and source-lineage mapping.
- Baseline code/commands and environment.

Do not substitute a synthetic benchmark for a real workload. Synthetic fixtures may supplement edge-case tests only.

## 3. Alternatives comparison

| Option | Choose when | Measure/inspect |
|---|---|---|
| SQL recursive CTE (SQLite/PostgreSQL) | Existing relational data, transactional updates, bounded recursive queries | Query complexity, indexes, explain plans, lineage schema |
| RDF store + SPARQL | RDF semantics/interoperability/ontology ecosystem required | Standards coverage, query features, operations, data conversion |
| Property graph + Cypher | Persistent shared graph and rich traversal are core workload | Operational overhead, traversal latency, indexing |
| Existing in-memory graph library | Data fits process memory and library semantics fit | API fit, maintenance, provenance extension cost |
| Custom Clojure immutable core | Existing options fail a demonstrated requirement or learning/reuse goal is explicitly valued | Correctness, clarity, memory, latency, maintenance |

Compare at least two credible options using the same fixture and query suite. The simplest adequate option should win even if it is not Clojure.

## 4. Feasibility spike

Time-box the spike. Implement only:
1. Input validation for a documented fixture.
2. Immutable graph construction.
3. One triple-pattern query and one conjunctive join.
4. One bounded traversal with cycles.
5. Provenance retained through query result.
6. Differential comparison against a simple reference/baseline.

Do not implement persistence, server APIs, full SPARQL, ontology inference, or elaborate indexing in the spike.

## 5. Measurements

Record correctness first, then:
- load time and records/sec;
- peak resident memory and graph-size growth;
- p50/p95 query latency for the agreed query mix;
- traversal visited/result counts;
- baseline query complexity and operational burden;
- implementation size and dependency footprint.

Capture CPU, OS, JDK, Clojure version, JVM flags, fixture hash, warm-up, repetitions, and raw output. Do not publish numeric thresholds until the dataset and consumer agree on them.

## 6. G0 exit checklist

- [ ] Consumer and problem validated.
- [ ] Dataset owner/license/privacy/retention documented.
- [ ] Sanitized representative fixture and checksum committed or securely referenced.
- [ ] Query catalogue and expected outputs reviewed.
- [ ] Identity, literal, duplicate, conflict, provenance, and atomicity semantics decided.
- [ ] At least two alternatives compared on equivalent workloads.
- [ ] Feasibility spike passes correctness and resource-bound tests.
- [ ] Success thresholds and stop conditions accepted.
- [ ] Technology and boundary decision recorded in ADR.

## 7. Stop / narrow conditions

Stop or choose an existing tool if SQL/RDF/property-graph tooling satisfies the use case with lower total cost. Narrow scope if only one query family is required. Do not proceed if dataset licensing/privacy is unresolved, provenance cannot be retained lawfully, or bounded execution cannot be guaranteed.

## 8. G0 outcome

**Pending.** No production implementation or technology lock is authorized by this document.
