# Image Compute Engine — G0 Workload Capture and Profiling Record

- Status: G0 evidence template; no gate approval implied
- Gate: G0 pending
- Priority: 2
- Rule: profile the actual end-to-end Python workflow before selecting a native kernel

## 1. Workload identity and data governance

| Field | Required value |
|---|---|
| Workflow owner / consuming application | |
| Repository, revision, and entry point | |
| Business or user outcome | |
| Input origin and license | |
| Privacy classification / sanitization approval | |
| Retention and deletion rules | |
| Representative fixture location and SHA-256 | |
| Capture date and environment | |

Do not place personal, confidential, or regulated images in the repository. A fixture must have explicit permission for storage and benchmarking. Synthetic images are useful for edge cases but do not prove representativeness.

## 2. Pipeline map

Document each stage in execution order. Include decode, color conversion, resize/crop, filtering, compositing, encode, disk/network I/O, and Python orchestration where applicable.

| Stage ID | Operation / library | Input → output | Calls per image/batch | Time share | Allocations/copies | Parallelism |
|---|---|---|---:|---:|---:|---|
| | | | | | | |

Attach the unmodified baseline code or a reproducible revision reference. Identify whether the bottleneck is compute, memory bandwidth, allocation, codec, I/O, or orchestration. Do not infer a native-kernel opportunity from total runtime alone.

## 3. Representative input profile

Capture distributions, not just one convenient image:

- Width/height and aspect-ratio percentiles.
- Pixel formats, channel order, component type, dtype, and endianness.
- Contiguous versus strided/padded layout; row stride and offsets.
- Alpha presence and straight/premultiplied semantics.
- Color space/transfer function and metadata behavior.
- Batch-size distribution, concurrency, throughput target, and latency objective.
- Peak resident memory and allowed additional memory.
- Supported OS, CPU architecture, Python versions, and deployment constraints.

Record minimum, median, p95, and maximum dimensions. Establish maximum accepted dimensions and checked byte-size limits before allocating native buffers.

## 4. Profiling protocol

1. Pin the baseline commit, dependencies, input fixture hashes, and machine.
2. Warm up codecs/JIT paths where applicable; distinguish cold-start from steady-state.
3. Profile the full pipeline and attribute time to individual stages.
4. Repeat representative batches under documented thread settings.
5. Capture wall time, CPU time, peak RSS, allocation volume, copy count, and throughput.
6. Save raw profiler output and summarized p50/p95 results.
7. Re-run the baseline after any environment or fixture change.

A kernel is a candidate only if its measured contribution is material and the expected end-to-end benefit exceeds FFI, copying, packaging, and maintenance costs.

## 5. Kernel semantic contract

Before implementing the Python reference or Rust spike, specify:
- Exact operation and parameter units/ranges.
- Channel order, component type, layout, and stride rules.
- Color-space assumptions and whether conversion is in or out of scope.
- Alpha handling, edge behavior, rounding, saturation, and output dtype.
- NaN/infinity behavior for floating-point inputs.
- Mutation and aliasing policy; default is borrowed read-only input and owned output.
- Cancellation and resource-limit behavior, if required.

Create golden fixtures for normal, degenerate, boundary, alpha, color, and malformed-layout cases. Define exact equality or an explicit numeric tolerance before comparing outputs.

## 6. Alternative comparison

Compare semantically equivalent implementations, as relevant:
- Existing baseline library and optimized usage.
- NumPy/Pillow/OpenCV.
- Numba or Cython.
- Rust crate/kernel with PyO3.

For each alternative record version, implementation effort, output parity, cold/warm performance, end-to-end latency, FFI/copy/allocation costs, peak memory, threading, license, and platform support. Do not compare different interpolation, color, alpha, or edge semantics as if they were equivalent.

## 7. Rust/PyO3 boundary checks

The spike must test:
- Checked arithmetic for dimensions, row bytes, strides, offsets, and total span.
- Final-row buffer bounds and insufficient buffers.
- Input immutability and output lifetime after Python references are released.
- Stable mapping of native errors to Python exceptions.
- No panic crossing the FFI boundary.
- GIL release only while no Python object/API is accessed and all buffer lifetimes remain valid.
- Concurrent calls and prevention of uncontrolled nested thread pools.
- Safe Rust by default; every unsafe block requires a local safety argument and review.

## 8. Required benchmark record

| Field | Value |
|---|---|
| Run ID / date / commit | |
| Python, OS, CPU, RAM | |
| Fixture hashes / dimensions / formats | |
| Baseline and candidate versions | |
| Warm-up / repetitions / thread settings | |
| Kernel-only p50 / p95 | |
| End-to-end p50 / p95 | |
| Copies / allocations / peak RSS | |
| Output parity / tolerance | |
| Wheel target / clean-install result | |
| Raw profile and benchmark artifacts | |

## 9. G0 exit and stop rules

G0 requires an accepted real workload and representative fixture; measured proof of a material bottleneck; approved pixel semantics and golden outputs; fair comparison against at least two relevant alternatives; a tested ownership/GIL/error/bounds contract; reproducible clean wheel build/install for one declared target; and an agreed measurable benefit threshold.

If the Python baseline or an established library meets the target with lower total cost, do not add a Rust extension. If the end-to-end improvement is negligible, reject the native kernel even if its isolated benchmark is faster.

**Current decision: G0 remains pending.** This template does not select a kernel, claim speedup, or authorize a production release.
