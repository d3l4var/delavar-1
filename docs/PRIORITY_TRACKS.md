# Priority Engineering Tracks

- Status: Active discovery priorities; neither project has passed G0
- Date: 2026-12-26
- Decision: Knowledge Graph Engine first; Image Compute Engine second
- Scope: Discovery, feasibility evidence, and implementation readiness

## Purpose

This document records the current portfolio focus. It changes the order of work, not the evidence standard: prioritizing a project does not approve its implementation, select every candidate technology, or waive G0.

## Priority order

1. **Knowledge Graph Engine** — primary track. Establish a real dataset/query workload, validate graph semantics and provenance, and test whether a small immutable Clojure core is justified.
2. **Image Compute Engine** — secondary track. Establish a measured Python image-processing bottleneck, select one representative kernel, and validate a safe Rust/PyO3 boundary end to end.
3. Other tracks — remain documented and maintained, but receive no implementation priority until this focus is reviewed.

The two tracks remain independent. Do not combine them merely to demonstrate multi-language integration.

## Track A — Knowledge Graph Engine

### Intended standalone outcome

An in-memory graph library and CLI that can validate and import a documented dataset, execute a deliberately small query surface, perform bounded traversal, and return provenance-aware results. Persistence, a graph server, and a general-purpose query language are out of scope until workload evidence requires them.

### Discovery work

1. Select one real dataset and one consuming workflow. Record ownership, license, privacy constraints, update frequency, expected size, and source provenance.
2. Capture representative queries, including at least one multi-hop question that is awkward or costly in the current workflow.
3. Define a baseline using the simplest credible option: SQLite/PostgreSQL recursive CTEs, an existing in-memory graph library, or an RDF/SPARQL engine where standards semantics are required.
4. Decide whether the domain needs RDF-compatible identifiers/literals and interoperability, or whether a deliberately smaller triple contract is sufficient. Do not claim RDF compatibility without conformance evidence.
5. Define identity, predicate direction, literal datatypes/language tags, duplicate handling, contradictory assertions, and import atomicity before freezing the public model.
6. Verify Clojure runtime/library suitability and a narrow Python ingestion boundary. Keep the boundary language-neutral; do not make a Python↔Clojure bridge a prerequisite if JSON/NDJSON or a CLI is sufficient.

### Feasibility spike

- Build a small, license-compatible fixture with source identifiers and provenance.
- Implement only triple validation, immutable graph construction, one pattern query, and one bounded traversal with cycle detection.
- Exercise duplicate/conflict cases, malformed/oversized imports, Unicode/literal handling, and depth/visited/result limits.
- Compare correctness, query clarity, implementation complexity, memory, and latency against the selected baseline.
- Record reproducible commands, fixture hashes, environment, and results.

### G0 exit evidence

- [ ] Real dataset, consumer, and query catalogue accepted.
- [ ] Provenance and licensing/privacy constraints documented.
- [ ] At least two credible alternatives compared on the same fixture.
- [ ] Core semantics and stop conditions decided.
- [ ] Feasibility spike and resource-limit tests reproducible.
- [ ] Standalone value and measurable acceptance thresholds agreed.

## Track B — Image Compute Engine

### Intended standalone outcome

A small Rust library exposed through a stable Python API, containing only one or two kernels justified by a measured workload. Python remains responsible for file I/O and orchestration; Rust owns compute. This is not a general image framework.

### Discovery work

1. Identify a real Python image pipeline and capture representative input dimensions, formats, channels, strides, batch sizes, and throughput/latency expectations.
2. Profile the existing implementation before choosing a kernel. Keep a reproducible Python/NumPy or existing-library baseline.
3. Compare NumPy, Pillow, OpenCV, Numba, Cython, and suitable Rust crates for the selected operation. Choose Rust only if the measured gap and maintenance trade-off justify FFI.
4. Specify exact pixel semantics: channel order, component type, alpha representation, color space, rounding, saturation, and edge behavior.
5. Decide whether arbitrary strided NumPy buffers are required or whether a contiguous-buffer contract is acceptable.
6. Prove PyO3 ownership, lifetime, copying/mutation, exception mapping, and GIL policy before expanding the API.

### Feasibility spike

- Implement a clear Python reference and golden fixtures for one selected kernel.
- Implement the equivalent kernel in safe Rust and expose one PyO3 function.
- Test contiguous and strided inputs as applicable, malformed dimensions, checked-size overflow, insufficient buffers, and object lifetime.
- Benchmark kernel-only and end-to-end paths, including FFI, copies, allocations, and peak memory.
- Build and install a wheel from a clean environment on one explicitly declared target.

### G0 exit evidence

- [ ] Real workload and measured bottleneck identified.
- [ ] Kernel semantics and golden fixtures accepted.
- [ ] At least two credible alternatives compared fairly.
- [ ] Buffer ownership, stride, error, and GIL contracts tested.
- [ ] End-to-end improvement meets an agreed threshold, or a different measurable benefit is demonstrated.
- [ ] Clean wheel build/install is reproducible for the declared initial target.

## Shared engineering rules

- Keep the projects independently buildable, testable, and releasable.
- Prefer safe Rust; every unsafe block requires a local safety argument.
- Bound graph traversal, input sizes, image dimensions, allocations, and execution resources.
- Use property, differential, golden, fuzz, and boundary tests where appropriate.
- Benchmark equivalent semantics and report environment, repetitions, distributions, copies, and allocations.
- Do not claim performance, compatibility, security, or production readiness without reproducible evidence.
- Do not add persistence, distributed infrastructure, extra languages, or cross-project integration without a demonstrated requirement.
- A milestone is complete only when code, tests, documentation, and verification evidence are committed.

## Decisions still required from the project owner

- Knowledge Graph: which real dataset and recurring query/workflow should be the first validation fixture?
- Image Compute: which existing Python image workload is slow, and can a representative input plus current baseline be supplied?
- Until those inputs exist, continue discovery documentation and alternatives research; do not invent a workload or mark G0 passed.
