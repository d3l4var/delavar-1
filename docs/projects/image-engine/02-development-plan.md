# Image Compute Engine — Development and Verification Plan

- Status: Proposed gated plan
- Current gate: G0 pending
- Priority: 2

## Delivery strategy

Profile first. Do not create a native implementation merely to demonstrate Rust. The feasibility spike must compare semantically equivalent Python and native implementations, including FFI, copies, and allocation overhead.

## Phase 0 — G0 workload discovery

| Work item | Deliverable | Exit evidence |
|---|---|---|
| Capture workflow | Pipeline description and representative inputs | Dimensions, formats, batch sizes, throughput |
| Profile baseline | Reproducible profile and baseline code | Identified hot kernel and share of total runtime |
| Define semantics | Kernel contract and golden fixtures | Channels, color space, alpha, rounding, edge cases |
| Compare alternatives | Evaluation report | NumPy/Pillow/OpenCV/Numba/Cython/Rust crates as relevant |
| FFI spike | One safe Rust function exposed to Python | Ownership, lifetime, errors, GIL behavior tested |
| Benchmark | Reproducible results | Kernel-only and end-to-end latency/memory |
| Gate review | G0 decision | Accept, narrow, replace, defer, or stop |

## Phase 1 — G1 native foundation (after G0)

1. Pin Rust toolchain, Python support, PyO3/maturin versions.
2. Create crate and Python package with a minimal API.
3. Implement checked dimensions/layout and explicit buffer ownership.
4. Add stable exception mapping and package metadata.
5. Configure formatting, clippy, Python lint/type checks, and CI.

Exit: clean build/install, API smoke test, no undocumented unsafe code.

## Phase 2 — G2 first kernel

1. Implement reference Python function and golden fixtures.
2. Implement equivalent safe Rust kernel.
3. Add edge, overflow, alpha/color, and boundary tests.
4. Add differential/property tests.
5. Measure copies, allocations, and end-to-end call path.

Exit: correctness parity and agreed benefit threshold.

## Phase 3 — G3 hardening and platform packaging

- Fuzz dimensions, strides, lengths, and parameters.
- Run Rust tests, Python API tests, concurrency/GIL tests, and sanitizers/Miri where applicable.
- Build/install wheels in clean environments for every declared target.
- Validate source distribution and fallback build if supported.
- Scan dependencies/licenses and verify artifact provenance.

Exit: supported matrix proven, no high-severity memory-safety defect, reproducible release artifact.

## Phase 4 — G4 optimization and optional second kernel

Only optimize after profile data. Consider SIMD, threading, or additional kernels only when they improve the real workload and do not create oversubscription. A second kernel requires its own contract, reference, fixtures, and acceptance evidence.

## Test strategy

- Rust unit tests for checked arithmetic, views, and kernel semantics.
- Python API tests for shapes, dtypes, exceptions, and object lifetime.
- Golden fixtures and differential tests against reference.
- Property tests for dimensions and numeric boundary behavior.
- Fuzz tests for malformed metadata and buffer lengths.
- Concurrency tests for GIL release and independent calls.
- Packaging tests in clean environments.
- Benchmarks for kernel-only and full pipeline including copies and allocations.

## CI requirements

Run rustfmt check, clippy with warnings policy, cargo test, Python lint/type/API tests, package build, and wheel smoke install. Run OS/Python matrix only where supported. Keep benchmark data as artifacts; avoid unstable absolute timing gates on shared CI runners.

## Definition of done

A milestone is complete only with implementation, reference tests, memory/ownership evidence, documentation, clean build/install, and reproducible benchmark or correctness evidence. No platform or speed claim without corresponding test artifacts.
