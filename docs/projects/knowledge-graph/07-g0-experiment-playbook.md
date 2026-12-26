# Knowledge Graph Engine — Reproducible G0 Experiment Playbook

- Status: G0 support artifact; no gate approval implied
- Gate: G0 pending
- Priority: 1
- Applies to: discovery fixture, throwaway feasibility spike, and alternative comparison

## 1. Evidence classes

Every result must be labelled with exactly one class:

| Class | Meaning | May satisfy real-workload G0 evidence? |
|---|---|---|
| `REAL_SANITIZED` | Derived from an identified, licensed, privacy-reviewed consumer dataset | Yes, after owner approval |
| `SYNTHETIC_TEST_ONLY` | Generated data used to test algorithms and limits | No |
| `PUBLIC_REFERENCE` | Public dataset with recorded provenance and license | Only if the intended consumer accepts it as representative |
| `UNVERIFIED_SAMPLE` | Sample without complete origin, license, or lineage | No |

Never promote a synthetic or unverified fixture to real evidence by changing its label. Record the generator version and seed for synthetic data.

## 2. Fixture contract

Use versioned JSONL. One record represents one assertion and its source lineage:

```json
{"schema_version":1,"subject":"urn:kg:service:api","predicate":"urn:kg:depends-on","object":{"kind":"iri","value":"urn:kg:library:auth"},"provenance":{"source_id":"repo-snapshot-2026-12","record_id":"manifest:api:auth"}}
{"schema_version":1,"subject":"urn:kg:library:auth","predicate":"urn:kg:depends-on","object":{"kind":"iri","value":"urn:kg:library:crypto"},"provenance":{"source_id":"repo-snapshot-2026-12","record_id":"manifest:auth:crypto"}}
```

This is an illustrative schema, not a finalized RDF profile. Before accepting a real fixture, decide:
- Identifier and literal canonicalization, language tags, datatype handling, and blank-node scope.
- Whether assertion identity is triple-only or triple-plus-context.
- Duplicate assertion behavior and multi-source provenance merge behavior.
- Whether contradictory and explicit negative facts are representable.
- Import atomicity and maximum bytes, records, literal size, and per-record size.

The fixture manifest must record evidence class, owner, source URL or internal origin, license, privacy classification, retention, extraction timestamp, schema version, SHA-256, record count, distinct subjects/predicates/objects, degree distribution, maximum literal size, and lineage mapping. Do not commit sensitive source data; use an approved private artifact location and commit only its manifest/checksum when required.

## 3. Query catalogue format

Capture at least ten representative queries, or document why fewer cover the real workload. Each entry must include:
- Stable query ID and plain-language intent.
- Pattern/parameters in the proposed query syntax.
- Expected bindings and provenance references.
- Frequency or importance, current implementation, and current cost.
- Result cardinality and acceptable completeness/latency requirements.
- Whether it needs joins, filters, reverse edges, multi-hop traversal, or cycle handling.

At least one query must traverse multiple hops. Include empty-result, high-degree, duplicate-source, and cycle cases where applicable. Expected results must be independently reviewed by the dataset owner.

## 4. Equivalent relational baseline

Use a recursive CTE baseline when the data and semantics fit a relational representation. The following is a starting point for a disposable SQLite/PostgreSQL experiment; adapt types and syntax to the selected database and record the exact engine/version.

```sql
CREATE TABLE assertion (
  assertion_id TEXT PRIMARY KEY,
  subject TEXT NOT NULL,
  predicate TEXT NOT NULL,
  object TEXT NOT NULL,
  source_id TEXT NOT NULL,
  source_record_id TEXT NOT NULL
);
CREATE INDEX assertion_spo ON assertion(subject, predicate, object);
CREATE INDEX assertion_pos ON assertion(predicate, object, subject);

-- Bounded forward traversal for one predicate.
WITH RECURSIVE walk(node, depth, path) AS (
  SELECT :start_node, 0, '|' || :start_node || '|'
  UNION ALL
  SELECT a.object, w.depth + 1, w.path || a.object || '|'
  FROM walk AS w
  JOIN assertion AS a ON a.subject = w.node
  WHERE a.predicate = :predicate
    AND w.depth < :max_depth
    AND instr(w.path, '|' || a.object || '|') = 0
)
SELECT node, depth FROM walk
ORDER BY depth, node
LIMIT :max_results;
```

The delimited path expression is illustrative only: identifiers containing the delimiter require a collision-safe encoding. Production-quality comparison must use safe path representation, enforce a visited-node budget and elapsed-time budget, expose truncation/completeness, and retain all relevant provenance. Do not compare a lineage-aware graph result to a SQL result that silently drops lineage.

Select at least one additional credible alternative based on the actual semantics: an RDF/SPARQL store, property-graph engine, or maintained in-memory graph library. Record why it is relevant; do not force an irrelevant comparison.

## 5. Spike scope and parity rules

The throwaway spike may implement only:
1. Fixture validation and bounded import.
2. Immutable graph construction.
3. Triple-pattern matching.
4. One conjunctive join.
5. One bounded traversal with cycle detection.
6. Provenance-preserving results and export.
7. Differential checks against a simple reference evaluator and selected baseline.

Use identical fixture bytes, query semantics, output requirements, and resource limits. Compare correctness before performance. Preserve duplicate-source provenance consistently. A query stopped by any limit must report incomplete status, never a successful complete result.

## 6. Measurement protocol

Record, for every run:
- Commit, fixture SHA-256, evidence class, query-suite version, and command line.
- OS/kernel, CPU, RAM, JVM/JDK, Clojure, database and graph-tool versions.
- Database schema/indexes/configuration and JVM flags/warm-up.
- Number of repetitions, cold/warm policy, concurrency, and cache policy.
- Import throughput, peak RSS, graph/index memory, p50/p95 query latency, visited nodes, result count, and limit status.
- Correctness/differential outcome and raw machine-readable output.

Run alternatives on the same host and fixture. Separate setup/import from query timing; report both. Do not publish a single best run. Report distributions and explain outliers. Do not set numeric acceptance thresholds until the consumer has agreed to them.

## 7. Required run record

Copy this block for each experiment:

| Field | Value |
|---|---|
| Run ID / date | |
| Evidence class | |
| Commit / tool versions | |
| Fixture SHA-256 / query-suite version | |
| Alternative and configuration | |
| Commands / repetitions | |
| Correctness and provenance parity | |
| Import time / records per second | |
| Peak RSS / graph memory | |
| Query p50 / p95 | |
| Visited / returned / truncated | |
| Known limitations / raw artifact | |

## 8. G0 decision rules

G0 can pass only after the consumer accepts the real dataset, query catalogue, semantics, privacy/license/retention, alternatives, and measurable thresholds; the spike is reproducible and respects all resource limits; and an ADR records the chosen boundary and stop conditions.

Stop or narrow the project if a maintained alternative satisfies the accepted workload with lower total cost. Defer if provenance cannot be retained lawfully, the fixture is not representative, or bounded execution cannot be guaranteed.

**Current decision: G0 remains pending.** This playbook does not authorize production implementation or establish that Clojure is the preferred solution.
