# Image Compute Engine — Initial Architecture and Design

- Status: Proposed architecture; kernel and buffer choices remain gated by G0
- Gate: G0 pending

## 1. Context and quality attributes

The project isolates a measured image kernel from a Python workflow. Priorities are exact semantics, memory safety, predictable ownership, low integration overhead, reproducible packaging, and measured end-to-end value.

## 2. System boundary

Python application / file I/O → Python validation and adapter → PyO3 call boundary → safe Rust image-view validation → selected kernel → output buffer/result → Python workflow.

Rust does not own file paths, Python application state, or image decoding unless the workload explicitly proves that boundary should move. The native API should accept already-decoded pixel data initially.

## 3. Component responsibilities

| Component | Responsibility | Constraints |
|---|---|---|
| Python facade | Public ergonomic API, dtype/shape checks, exceptions | No hidden semantic conversion |
| Buffer adapter | Establish ownership/lifetime and layout | Explicit copy/borrow policy |
| Rust ImageView | Validated dimensions/format/stride view | Checked arithmetic before slicing |
| Kernel | One documented transformation | Deterministic semantics |
| Output owner | Own or return result storage | No dangling Python/Rust references |
| Benchmark harness | Equivalent baseline and native timing | Includes FFI/copies/allocations |

## 4. Proposed initial layout profile

A narrow first profile may use unsigned 8-bit components, interleaved channels, HWC layout, and contiguous rows. This is a proposal only; confirm against the real workload. If arbitrary strides are required, model row stride explicitly and validate that the final addressed byte lies within the backing allocation.

Dimensions and byte sizes use checked arithmetic. Reject zero/negative dimensions, unsupported channel count, inconsistent stride, undersized buffers, and overflow before allocation or pointer access.

## 5. Ownership and mutation

Every function documents whether input is borrowed read-only, copied, or mutated, and whether output is newly allocated or reuses caller storage. Default to read-only input plus owned output for a simple safe contract. Do not expose raw pointers in the Python API. Zero-copy is not a goal by itself; prove its value and safety before adopting it.

## 6. GIL and concurrency

Keep the GIL while inspecting or manipulating Python objects. Release it only after extracting a Rust-owned buffer/view whose lifetime is proven independent of Python API calls. Do not share mutable buffers across threads without an explicit synchronization/ownership contract. Avoid nested parallelism when NumPy/OpenCV or the host application already uses worker threads.

## 7. Kernel semantics

Each kernel has a written mathematical definition, channel interpretation, alpha behavior, color-space assumptions, edge handling, rounding, saturation, and output dtype. Maintain a simple Python reference. Do not compare benchmark numbers unless semantic equivalence is verified first.

## 8. Error handling

Separate invalid shape/layout, unsupported format, insufficient buffer, invalid parameter, allocation failure, cancellation/limit, and internal native failure. Map these to stable Python exception categories. Never unwind a Rust panic across the FFI boundary; convert panics to a controlled error where the binding/runtime supports it.

## 9. Security and robustness

Treat dimensions, strides, buffer metadata, and parameters as untrusted. Use checked multiplication/addition, enforce maximum pixels/bytes, and avoid unbounded allocation. Safe Rust is default. Any unsafe block documents pointer provenance, bounds, alignment, aliasing, lifetime, and why safe alternatives are insufficient.

## 10. Packaging and deployment

Python package with a small stable facade and platform-specific wheels built using maturin. Pin Rust/Python/build dependencies. Declare support only for tested interpreter/OS/architecture combinations. Build in clean environments; retain wheel hashes and provenance. Source builds may be offered separately but must be tested.

## 11. Deferred decisions

Kernel choice, color model, channel layouts, arbitrary strides, NumPy dependency, GIL policy, parallelism, Python version matrix, manylinux/macOS/Windows targets, and release strategy remain open until G0 evidence.
