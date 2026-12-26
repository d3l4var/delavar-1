# Image Compute Engine — Discovery and Alternatives

- Status: Proposed discovery plan
- Gate: G0 — not yet passed
- Related: 00-project-brief.md through 04-domain-contracts-and-verification.md; ../../DISCOVERY_REGISTER.md

## Problem hypothesis

A Python image-processing workflow may contain computational kernels whose runtime or memory behavior is a demonstrated bottleneck. A native implementation can help, but conversion, copying, allocation, packaging, and FFI overhead can erase kernel-level gains.

**Hypothesis, not validated fact:** a small Rust core exposed to Python can improve selected kernels while preserving a safe, convenient Python API.

## Candidate user and first scenario

Candidate user: a Python developer processing batches of images with a repeatable workload. Candidate scenario must identify a real pipeline, image dimensions/formats, throughput target, acceptable numeric differences, and current baseline. No particular filter or transform is selected yet.

## Standalone deliverable

A focused Rust library with a small Python binding, strict image/buffer layout validation, deterministic kernels, stable exception mapping, and reproducible wheels for a declared platform matrix. Start with one or two kernels, not a general image framework.

## Alternatives

| Alternative | Strength | Why build/why not |
|---|---|---|
| NumPy vectorization | Mature, low integration cost | First baseline; sufficient for many pixel operations |
| Pillow / OpenCV | Broad, optimized, maintained functionality | Prefer when an existing operation meets requirements |
| Numba / Cython | Native acceleration with Python-oriented workflow | Compare before adding a Rust/FFI boundary |
| Existing Rust image crates | Reuse optimized codecs and kernels | Prefer rather than reimplementing established algorithms |
| Custom Rust + PyO3 | Memory safety and control over focused native kernels | Justified only by a measured gap and acceptable packaging burden |

## Differentiation test

Use identical input/output semantics and fixtures for NumPy/Pillow/OpenCV or the current production baseline and Rust. Measure kernel-only and end-to-end time, allocation count, copy volume, peak memory, packaging friction, and correctness. A kernel-only speedup is insufficient if the Python call path is slower.

## Feasibility spike

1. Select a real bottleneck and exact kernel semantics (format, channels, alpha, color space, rounding).
2. Build a simple Python reference implementation and golden fixtures.
3. Implement the same operation in safe Rust and expose one PyO3 function.
4. Test contiguous and strided buffers, invalid dimensions, overflow, insufficient length, and lifetime/ownership.
5. Measure borrowed versus copied input and output, GIL policy, and allocation overhead.
6. Build/install a wheel in a clean environment on one target platform before expanding the matrix.

## Metrics and acceptance hypotheses

- Differential output matches exact or explicitly defined tolerance.
- Malformed buffers fail safely before pointer access or allocation overflow.
- End-to-end throughput improves by an agreed amount on the actual workload, or memory use/latency improves in another measurable way.
- No dangling views or undocumented mutation/copy behavior.
- Packaging and installation are reproducible for every declared target.

The minimum meaningful speedup and supported target matrix are open decisions.

## Risks and constraints

Unsafe buffer access can cause memory corruption. Pixel semantics differ between libraries. GIL release is safe only when Python objects are not accessed. ABI/wheel support increases maintenance. Benchmark fairness requires equivalent semantics, warmed runs, controlled thread counts, and reporting distributions.

## Open decisions

- What actual workload is slow, and how is the bottleneck profiled?
- Which one or two kernels matter?
- Which pixel formats and color spaces are required?
- Must the API accept arbitrary NumPy strides, or may it require contiguous buffers?
- What Python/OS/architecture matrix is necessary?
- Is Rust/PyO3 better than Numba/Cython for this case?
- What performance or memory improvement justifies long-term binding maintenance?

## G0 outcome

**Pending.** No Rust kernel is approved until the Python baseline and real bottleneck are measured.
