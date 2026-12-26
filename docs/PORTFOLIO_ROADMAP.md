# Portfolio Roadmap

- Status: Active discovery focus; implementation order remains gated by G0
- Date: 2026-12-26

This roadmap describes lifecycle gates and candidate work, not calendar commitments. The active discovery order is Knowledge Graph Engine first and Image Compute Engine second. This is a prioritization decision, not an approval to implement either project. No project enters implementation until its G0 exit criteria are met and its brief is accepted.

## Phase 0 — Priority discovery and selection

### Priority 1 — Knowledge Graph Engine

Validate one real dataset and consuming workflow; capture representative multi-hop queries; define provenance, identity, literal, duplicate/conflict, and import semantics; compare a relational recursive-query baseline and an established graph/RDF alternative where appropriate. Run a small Clojure feasibility spike only after the fixture and semantics are defined. Keep Python ingestion behind a language-neutral boundary unless a direct bridge is justified.

G0 exit: accepted dataset/query fixture, alternatives comparison, explicit graph semantics, bounded traversal/import tests, reproducible measurements, and agreed standalone success criteria.

Detailed plan: [Knowledge Graph Engine priority track](PRIORITY_TRACKS.md#track-a--knowledge-graph-engine).

### Priority 2 — Image Compute Engine

Identify and profile a real Python image-processing bottleneck; choose one or two kernels only after comparing NumPy, Pillow, OpenCV, Numba, Cython, and relevant Rust crates. Define pixel/buffer semantics, implement equivalent Python and safe Rust references, and validate the PyO3 ownership/GIL/error boundary. Measure end-to-end performance including copies, allocations, and FFI overhead.

G0 exit: representative workload, golden fixtures, fair baseline, tested buffer contract, reproducible end-to-end benefit, and a clean wheel build for the declared initial target.

Detailed plan: [Image Compute Engine priority track](PRIORITY_TRACKS.md#track-b--image-compute-engine).

## Remaining candidate tracks

DevOps Automation Engine, Business Rule Engine, Distributed Compute Lab, and Embedded Real-Time Controller remain documented but are deferred from active implementation priority. Their discovery records remain valid starting points if the focus is reassessed.

## Phase 1 — Standalone implementation

After G0 acceptance, approve a bounded brief and implementation milestone for each project independently. Require code, tests, documentation, reproducible build instructions, security/resource limits, and verification evidence for every milestone.

## Cross-project composition

Composition is a separate phase after at least two projects reach standalone acceptance and have stable, versioned interfaces. Select a real consumer scenario; define data ownership, protocol, authentication, retries, idempotency, observability, failure isolation, and measured resource cost.

Exit: end-to-end contract tests, measured operational cost, and an operational runbook.

## Reassessment rule

At every gate, compare user value, learning value, cost, risk, maintenance burden, and reuse potential. A candidate may be narrowed, replaced by an existing tool, deferred, or stopped. Do not integrate components merely to demonstrate communication.
