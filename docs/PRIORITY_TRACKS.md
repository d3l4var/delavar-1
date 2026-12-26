# Priority Engineering Tracks

- Status: Active discovery priorities; both projects remain G0 pending
- Date: 2026-12-26
- Decision: Knowledge Graph Engine first; Image Compute Engine second
- Scope: Discovery, feasibility evidence, and implementation readiness

## Purpose and governing rule

This document records portfolio focus, not a waiver of evidence gates. Prioritization does not approve implementation, select all candidate technologies, or claim that performance, interoperability, or user demand has been validated.

The detailed seven-document handbooks are the source of truth for project-specific contracts and execution:
- [Knowledge Graph Engine handbook](projects/knowledge-graph/)
- [Image Compute Engine handbook](projects/image-engine/)
- [Knowledge Graph G0 experiment playbook](projects/knowledge-graph/07-g0-experiment-playbook.md) — fixture evidence classes, query catalogue, SQL recursive-CTE baseline, parity rules, and run record.
- [Image Compute G0 workload capture](projects/image-engine/07-g0-workload-capture.md) — pipeline profiling, pixel semantics, FFI safety checks, alternatives, and benchmark record.

## Priority order

1. **Knowledge Graph Engine** — primary track. Validate a real dataset/query workload, graph semantics, provenance, bounded traversal, and whether a custom immutable Clojure core is justified.
2. **Image Compute Engine** — secondary track. Profile an actual Python image pipeline, select a kernel from measured evidence, and validate a safe Rust/PyO3 boundary end to end.
3. Other tracks remain documented but deferred.

The projects remain independent. Do not combine them merely to demonstrate multi-language integration.

## Track A — Knowledge Graph Engine

### Intended standalone outcome

An in-memory graph library and CLI that validates/imports a documented dataset, executes a small query surface, performs bounded traversal, and returns provenance-aware results. No persistence, graph server, general-purpose query language, or inference engine until evidence requires them.

### Required discovery inputs

- Dataset owner, origin, license, privacy classification, retention and refresh rules.
- Dataset dimensions and graph shape: entities, assertions, degree distribution, literal sizes, updates.
- Representative query catalogue with expected results and frequency; include a multi-hop query.
- Current workflow/baseline and its cost.
- Sanitized fixture with checksum and source-lineage mapping.

### Feasibility spike

- Validate terms and provenance on the fixture.
- Build an immutable graph.
- Implement pattern matching, a conjunctive join, and one bounded traversal with cycle detection.
- Preserve provenance in results and export.
- Compare correctness, query clarity, memory, latency, and complexity against at least two credible alternatives where practical (including a relational recursive-query baseline and an established graph/RDF option when relevant).
- Test malformed/oversized imports, Unicode/literal cases, duplicate/conflict cases, and all traversal budgets.

### G0 exit evidence

- [ ] Real consumer, dataset, and query catalogue accepted.
- [ ] License/privacy/retention and provenance rules documented.
- [ ] Identity, literal, duplicate/conflict, negative-fact, and import atomicity semantics decided.
- [ ] At least two credible alternatives compared on equivalent fixtures.
- [ ] Spike and resource-limit tests reproducible.
- [ ] Measurable success thresholds and stop conditions accepted.
- [ ] Technology/boundary ADR reviewed.

## Track B — Image Compute Engine

### Intended standalone outcome

A focused Rust library with a small Python API and only one or two kernels justified by a measured workflow. Python retains file I/O and orchestration; Rust owns selected compute.

### Required discovery inputs

- Actual Python pipeline and baseline code.
- Profile proving the selected operation is a material bottleneck.
- Privacy-safe representative inputs and checksums.
- Dimensions, formats, channels, dtype, strides, batch sizes, throughput/latency target.
- Pixel/color/alpha/rounding semantics and acceptable numeric differences.
- Peak memory, copy behavior, thread count, platform and package versions.

### Feasibility spike

- Implement a clear Python reference and golden fixtures for one selected kernel.
- Implement equivalent safe Rust and expose one PyO3 function.
- Validate ownership, lifetime, mutation, errors, GIL behavior, dimensions, checked-size overflow, and buffer bounds.
- Benchmark kernel-only and end-to-end paths, including FFI, copies, allocations, and peak memory.
- Build/install a wheel from a clean environment on one explicitly declared target.
- Compare with the current baseline and at least two relevant alternatives.

### G0 exit evidence

- [ ] Actual workload and measured bottleneck identified.
- [ ] Kernel semantics and golden fixtures accepted.
- [ ] Baseline and alternatives compared fairly.
- [ ] Buffer ownership, stride, error, and GIL contracts tested.
- [ ] End-to-end improvement meets an agreed threshold or another measurable benefit is accepted.
- [ ] Clean wheel build/install is reproducible for the initial target.
- [ ] Safety, licensing, platform, and maintenance constraints reviewed.

## Shared engineering rules

- Keep both projects independently buildable, testable, and releasable.
- Prefer immutable/pure core operations where appropriate; isolate I/O and effects.
- Prefer safe Rust; every unsafe block requires a local safety argument and review.
- Bound graph traversal, input sizes, image dimensions, allocations, and execution resources.
- Use property, differential, golden, fuzz, and boundary tests where appropriate.
- Benchmark equivalent semantics and report environment, repetitions, distributions, copies, and allocations.
- Do not claim performance, compatibility, security, or production readiness without reproducible evidence.
- Do not add persistence, distributed infrastructure, extra languages, or cross-project integration without demonstrated need.
- A milestone is complete only when code, tests, documentation, and verification evidence are committed.

## Decisions still required from the project owner

- **Knowledge Graph:** Which real dataset and recurring query/workflow should be the first validation fixture?
- **Image Compute:** Which existing Python image workload is slow, and can a representative privacy-safe input plus baseline/profile be supplied?

Until those inputs exist, continue discovery and alternatives research; do not invent a workload or mark G0 passed.
