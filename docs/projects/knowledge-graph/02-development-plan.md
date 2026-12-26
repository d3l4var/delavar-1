# Knowledge Graph Engine — Development and Verification Plan

- Status: Proposed gated plan
- Current gate: G0 pending; implementation milestones are conditional
- Priority: 1

## Delivery strategy

Do not start feature implementation until G0 is accepted. Execute the discovery spike first; it is deliberately throwaway unless the project passes the gate. Keep the core independently testable and the Python adapter optional.

## Phase 0 — G0 discovery

| Work item | Deliverable | Exit evidence |
|---|---|---|
| Identify consumer and dataset | Dataset profile and use-case note | Owner, license, privacy, refresh, size, queries |
| Capture query catalogue | Versioned representative queries | At least one multi-hop query and expected results |
| Define semantics | Domain decision record | Identity, terms, duplicate/conflict, negative facts |
| Select baseline | Reproducible baseline harness | SQL or established graph tool on same fixture |
| Feasibility spike | Minimal immutable core | Pattern match, provenance, bounded traversal |
| Measure | Results report | Correctness, latency, memory, complexity, reproducible commands |
| Gate review | G0 decision | Accept, narrow, replace, defer, or stop |

## Phase 1 — G1 foundation (only after G0)

1. Repository layout, pinned toolchain, formatting/lint/static analysis, CI.
2. Term and assertion model with validation and stable errors.
3. Immutable graph constructor and invariants.
4. Provenance representation and round-trip tests.
5. Public API documentation and compatibility policy.

Exit: model invariants, serialization fixtures, malformed input, deterministic behavior, and clean build pass.

## Phase 2 — G2 query engine

1. Triple pattern matching and binding representation.
2. Conjunctive joins with explicit query validation.
3. Supported filters and type semantics.
4. Bounded traversal and cycle detection.
5. Reference evaluator and optional indexes after profiling.

Exit: golden/differential tests, complexity/resource limits, stable ordering promises, and explainable limit outcomes.

## Phase 3 — G3 ingestion and CLI

1. Streaming JSONL parser and schema/version handling.
2. Batch validation and documented atomicity/partial acceptance.
3. CLI validate/import/query/export/inspect commands.
4. Structured diagnostics and exit-code contract.
5. Python adapter only if the workflow requires it.

Exit: clean-environment install, end-to-end fixture workflow, no silent drops, provenance preserved.

## Phase 4 — G4 hardening and release

- Property-based tests for normalization, immutability, joins, and graph invariants.
- Fuzz parser, term decoder, query parser, and traversal limits.
- Adversarial fixtures: cycles, high degree, duplicate/conflicting assertions, Unicode, huge literals, malformed encodings, truncated input.
- Differential testing against a simple reference evaluator and selected baseline.
- Benchmark memory/latency on representative fixture; report distributions and workload shape.
- Dependency/license review, vulnerability scan, reproducible package build, release notes, rollback instructions.

Exit: all critical tests green, resource limits enforced, no unresolved high-severity issue, docs match code.

## Test pyramid

- Unit: term parsing, validation, canonicalization, bindings, joins, traversal.
- Property: invariants, immutability, normalization idempotence, deterministic output.
- Golden: dataset import/export and query result fixtures.
- Differential: optimized evaluator vs simple reference and selected baseline.
- Fuzz: parsers, malformed terms, nested/oversized inputs.
- Integration: CLI process, exit codes, stdout/stderr, file behavior.
- Performance: representative query mix, graph shape, memory and latency.

## CI requirements

CI should pin runtime/tool versions and run format check, linter, unit/property/golden tests, integration tests, dependency/license checks, and package build. Benchmark CI should detect gross regressions but avoid noisy absolute timing gates on shared runners. Publish benchmark artifacts with commit and environment metadata.

## Definition of done

Every milestone includes code, tests, docs, reproducible commands, and evidence. No performance claim without same-fixture comparison. No release claim without clean install and compatibility policy. No gate may be marked passed based on documentation alone.
