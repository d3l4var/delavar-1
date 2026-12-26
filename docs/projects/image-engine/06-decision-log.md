# Image Compute Engine — Architecture Decision Log

This log records decisions and unresolved questions. Proposals are not accepted implementation decisions unless explicitly marked accepted.

## ADR-IMG-0001 — Profile before selecting a kernel

- Status: Accepted
- Decision: No kernel is selected until an existing Python workflow is profiled.
- Rationale: Avoid implementing an arbitrary filter and optimizing a non-bottleneck.
- Consequence: G0 requires a workload packet and reproducible baseline.

## ADR-IMG-0002 — Python owns workflow; Rust owns selected compute

- Status: Accepted as a boundary constraint; revisit if profiling demonstrates otherwise.
- Decision: Keep file I/O and orchestration in Python; expose a narrow native compute API.
- Rationale: Minimize scope and retain ecosystem compatibility.
- Consequence: End-to-end measurement includes conversion, FFI, copies, and allocation costs.

## ADR-IMG-0003 — Safe Rust by default

- Status: Accepted
- Decision: Unsafe Rust is exceptional and requires local safety justification, review, and tests.
- Rationale: Memory safety is a core project requirement, not a performance trade-off to waive casually.
- Consequence: A zero-copy or raw-pointer API requires a separate ADR.

## ADR-IMG-0004 — Initial buffer layout

- Status: Open
- Decision required: Contiguous HWC uint8 only, or arbitrary strides/dtypes/layouts.
- Trigger: Real workload and golden fixtures selected.

## ADR-IMG-0005 — Ownership and mutation

- Status: Proposed default, pending G0
- Decision: Prefer borrowed read-only input and owned output.
- Rationale: Clear lifetime and aliasing behavior.
- Consequence: Copy/allocation costs must be benchmarked; mutation or zero-copy requires evidence.

## ADR-IMG-0006 — GIL and parallelism

- Status: Open
- Decision required: Which calls release the GIL and whether internal parallelism is needed.
- Trigger: Kernel API and concurrency profile are measured.

## ADR-IMG-0007 — Supported wheel matrix

- Status: Open
- Decision required: Python versions, operating systems, architectures, and source-build support.
- Trigger: Actual deployment targets and CI capacity are known.
