# Image Compute Engine — Discovery, Alternatives, and G0 Decision

- Status: Active discovery plan
- Gate: G0 pending
- Priority: 2
- Review date: 2026-12-26

## 1. Hypothesis

An existing Python image pipeline has a measured CPU or memory bottleneck in a specific operation. A small Rust kernel could improve end-to-end behavior enough to justify native packaging and FFI maintenance. This is not yet validated.

## 2. Required workload packet

Before choosing a kernel, capture:
- Python package/runtime versions and current implementation.
- Representative input files or privacy-safe fixtures with checksums.
- Width, height, channel order, dtype, strides, image count, and batch distribution.
- Full pipeline timing and profile showing the operation's contribution.
- Throughput/latency target and acceptable numeric differences.
- Peak memory, copy behavior, thread count, and execution environment.
- Data ownership, privacy, licensing, and retention constraints.

A synthetic benchmark alone cannot pass G0.

## 3. Alternatives

| Alternative | When preferred | Comparison focus |
|---|---|---|
| NumPy vectorization | Operation maps efficiently to array primitives | Copies, memory bandwidth, code clarity |
| Pillow | Standard image transforms and file-oriented operations | Existing optimized implementation, semantics |
| OpenCV | Broad optimized computer-vision/image primitives | Build size, threading, channel/color conventions |
| Numba | Python-compatible numeric loops benefit from JIT | Warm-up, deployment, supported operations |
| Cython | Stable Python extension with typed loops | Build complexity and maintainability |
| Existing Rust crates | A crate already provides the required operation | API/semantics, dependency health |
| Custom Rust + PyO3 | Existing options miss measured requirements | End-to-end gain, safety, packaging burden |

Compare at least two credible alternatives plus the current baseline using the same inputs and semantic contract.

## 4. Feasibility spike

1. Select one profiled operation.
2. Write a clear Python reference and golden fixture suite.
3. Define exact pixel/layout/rounding/alpha semantics.
4. Implement one safe Rust function and one PyO3 binding.
5. Test ownership, buffer lifetime, invalid metadata, overflow, and exception mapping.
6. Benchmark kernel-only and end-to-end, including conversions, FFI, copies, allocations, and peak memory.
7. Build and install a wheel in a clean environment on one initial target.

No SIMD, GPU, unsafe zero-copy, or second kernel during this spike unless the workload makes it unavoidable and the ADR explains why.

## 5. Measurements and reporting

Report:
- baseline and candidate output equivalence;
- p50/p95 operation and full-pipeline latency;
- images/sec or pixels/sec;
- peak resident memory;
- allocations and bytes copied;
- CPU utilization and thread count;
- build/install time and wheel size;
- environment and raw benchmark artifacts.

Use warm-ups and repeated runs. Control thread pools. State whether timing includes decode/encode and file I/O. Never compare a native kernel to a Python implementation with different output semantics.

## 6. G0 exit checklist

- [ ] Actual workload and user/consumer identified.
- [ ] Profile proves selected kernel is a material bottleneck.
- [ ] Representative privacy-safe fixture and checksum exist.
- [ ] Exact pixel and numeric semantics documented.
- [ ] Current baseline and at least two alternatives compared fairly.
- [ ] PyO3 spike validates ownership, lifetime, errors, and GIL policy.
- [ ] End-to-end benefit meets agreed threshold or another measurable benefit accepted.
- [ ] Clean wheel build/install verified for initial target.
- [ ] Safety, licensing, maintenance, and platform constraints reviewed.
- [ ] ADR records technology and buffer contract decision.

## 7. Stop / narrow conditions

Prefer existing NumPy/Pillow/OpenCV/Numba/Cython functionality if it meets the target with lower cost. Stop if the bottleneck is I/O, decoding, orchestration, or memory copies rather than the selected kernel. Narrow to a single operation if only one dominates. Do not introduce unsafe code to chase a marginal speedup.

## 8. G0 outcome

**Pending.** No production kernel, platform promise, or performance claim is approved by this document.
