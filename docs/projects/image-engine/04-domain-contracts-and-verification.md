# Image Compute Engine — Domain Contracts and Verification Specification

- Status: Proposed contract baseline; actual formats/kernels remain G0 decisions
- Gate: G0 pending

## 1. Domain vocabulary

| Type | Responsibility | Invariant |
|---|---|---|
| ImageSpec | Width, height, channels, component type, layout | Values validated and bounded |
| PixelFormat | Channel order, component encoding, alpha semantics | Explicit, never inferred ambiguously |
| BufferView | Read-only or mutable memory region | Lifetime, bounds, stride, alignment explicit |
| ImageView | Logical image over a buffer | Every addressed byte lies within allocation |
| KernelSpec | Operation and parameters | Exact numeric/edge semantics documented |
| OutputImage | Owned result buffer and format | No dangling references |
| NativeError | Stable error category | Mapped to stable Python exception |

## 2. Shape and memory contract

Before any allocation or pointer arithmetic:
- Validate width and height are positive and within configured limits.
- Validate channel count and component type are supported.
- Use checked multiplication/addition for row bytes, stride, and total span.
- Validate row stride is at least the active row byte count.
- Validate the last accessed byte is within the exporter allocation.
- Validate alignment only when the selected operation/type requires it.
- Reject inconsistent metadata rather than silently reinterpret it.

A strided image's required span is not necessarily width × height × channels × bytes-per-component. Define the precise formula for the accepted layout, including row padding and offset, and test the final-row boundary.

## 3. Pixel semantics

Every kernel contract must state:
- channel order (e.g. RGB/RGBA/BGR/BGRA);
- component type and endianness;
- interleaved or planar layout;
- alpha representation (straight/premultiplied/ignored);
- color space and transfer function assumptions;
- operation formula and edge handling;
- rounding, saturation/clamping, and output type;
- treatment of NaN/infinity if floating point is supported.

No implicit color-space conversion or lossy cast is permitted unless the API says so.

## 4. Ownership and aliasing

Each Python function declares:
- whether input is borrowed read-only, copied, or mutable;
- whether output is newly allocated or may alias input;
- lifetime requirements for borrowed buffers;
- whether the call can release the GIL;
- whether concurrent calls are safe.

Default proposal: borrowed read-only input and owned output. Do not return a view into temporary Rust memory. Do not mutate caller data unless explicitly named and tested.

## 5. GIL and thread contract

Python C-API operations occur only while holding the GIL. Release the GIL only after data access is fully represented by Rust-owned state or a proven-lifetime buffer view, and reacquire before touching Python objects. Define whether internal parallelism is used and prevent uncontrolled nested thread pools.

## 6. Failure taxonomy

- INVALID_DIMENSIONS
- UNSUPPORTED_PIXEL_FORMAT
- INVALID_STRIDE_OR_LAYOUT
- BUFFER_TOO_SMALL
- SIZE_OVERFLOW
- RESOURCE_LIMIT
- INVALID_PARAMETER
- ALLOCATION_FAILURE
- CANCELLED (only if cancellation is supported)
- INTERNAL_NATIVE_ERROR

Each maps to a stable Python exception class/category. Native panics must not cross the FFI boundary.

## 7. Verification matrix

| Concern | Required tests/evidence |
|---|---|
| Arithmetic | Zero, negative, maximum, overflow dimensions and byte-size calculations |
| Layout | Contiguous, padded stride, offset, insufficient buffer, last-row boundary |
| Pixel semantics | Channel order, alpha, color space, rounding, saturation, edge pixels |
| Ownership | Input remains unchanged; output lifetime after input release; no dangling views |
| Aliasing | Overlapping input/output behavior explicitly rejected or defined |
| Python API | dtype/shape errors, exception mapping, object lifetime, GIL behavior |
| Concurrency | Independent calls, shared immutable input, no unsafe mutable sharing |
| Fuzzing | Random metadata, lengths, parameters, malformed exporters |
| Differential | Compare every output pixel to reference implementation |
| Packaging | Wheel tag, import, runtime smoke test per supported target |
| Performance | Kernel-only and end-to-end time, copies, allocations, peak memory |

## 8. Benchmark protocol

Record hardware/CPU, OS, compiler profile, Rust/Python/PyO3/maturin versions, input shape/format, baseline library and version, warm-up, repetition count, thread settings, copy count, allocations, and peak memory. Report p50/p95 and variability. Benchmark the complete user path as well as the isolated kernel. Validate output before timing. Avoid comparing different semantics or thread configurations.

## 9. Release evidence

Each release records commit, package version, wheel hashes/tags, toolchain, supported platform matrix, test/fuzz results, dependency/license review, and benchmark artifacts. Unsafe code requires review and safety rationale. No speed or platform support claim without reproducible evidence.
