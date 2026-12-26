# Knowledge Graph Engine — Architecture Decision Log

This log records decisions and unresolved questions. Accepted entries require rationale and date. Proposals are not accepted decisions.

## ADR-KG-0001 — Keep the first release in-process and in-memory

- Status: Accepted as a discovery constraint; revisit after workload measurement.
- Decision: Start with a library/CLI and in-memory graph. Do not add a server or persistent database to the first spike.
- Rationale: Minimize operational complexity and isolate graph semantics/query value.
- Consequence: Dataset reload cost and memory footprint must be measured; persistence may be reconsidered only with evidence.

## ADR-KG-0002 — Keep language boundaries neutral

- Status: Accepted as a discovery constraint.
- Decision: Python integration, if needed, uses a versioned JSONL/CLI boundary initially; no direct runtime bridge is required.
- Rationale: Avoid coupling Clojure core to Python runtime and packaging before proving need.
- Consequence: Define schema/version/error contracts and account for serialization cost.

## ADR-KG-0003 — RDF compatibility

- Status: Open.
- Decision required: Adopt RDF 1.1 term semantics and test conformance, or explicitly define a smaller domain-specific triple profile.
- Trigger: Dataset and interoperability requirements are known.

## ADR-KG-0004 — Assertion identity and conflicts

- Status: Open.
- Decision required: Set/multiset semantics, multiple provenance sources, contradictory facts, negative assertions, and temporal validity.
- Trigger: Representative dataset/query catalogue is accepted.

## ADR-KG-0005 — Import atomicity

- Status: Open.
- Decision required: Whole-file atomic import versus explicit batch-level partial acceptance.
- Trigger: Input size and operational recovery requirements are measured.

## ADR-KG-0006 — Query ordering and indexes

- Status: Open.
- Decision required: Which result ordering is guaranteed and which indexes are justified.
- Trigger: Public query contract and baseline measurements are complete.
