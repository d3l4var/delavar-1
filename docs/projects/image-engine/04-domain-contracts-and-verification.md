# Image Compute Engine — Domain Contracts and Verification

- Status: Proposed technical specification
- Related: 00-project-brief.md through 03-operations-runbook.md
- Rust/PyO3/maturin are candidates; supported targets must be proven.

## Domain model

| Concept | Responsibility | Invariant |
|---|---|---|
| ImageView | Logical image dimensions and pixel layout | Width, height, channels, stride and format are validated |
| Buffer | Backing memory region | Ownership, lifetime, mutability and alignment are explicit |
| PixelFormat | Channel and component interpretation | Color and alpha semantics are documented |
| Kernel | One deterministic transformation | Input/output shape and numeric behavior are specified |
| Result | Output buffer or normalized error | No dangling view or ambiguous ownership |

## Pixel and buffer contract
Specify supported channel order, component type, row stride, alignment, endianness assumptions, alpha representation, color space, and rounding/clamping behavior. Validate dimensions and checked byte-size arithmetic before allocation or pointer access. Reject inconsistent stride and buffer length. Define whether each API borrows, copies, mutates, or allocates output memory.

## Python/native boundary
Python owns file I/O and workflow; Rust owns compute kernels. Python objects must not be accessed after releasing the GIL. Any unsafe Rust block requires a local safety argument covering pointer validity, bounds, aliasing, alignment, and lifetime. Convert native failures into stable Python exception categories without leaking internal implementation details.

## Correctness semantics
For each kernel, define exact mathematical operation, boundary behavior, rounding, saturation, treatment of alpha, and color-space assumptions. Keep a simple reference implementation for differential tests. Do not compare performance unless both implementations have equivalent semantics and output correctness.

## Failure taxonomy
Invalid dimensions/layout, unsupported format, insufficient buffer, allocation failure, invalid parameter, cancelled/limit-exceeded operation where applicable, and internal native failure are distinct outcomes.

## Verification matrix

| Area | Required evidence |
|---|---|
| Layout | Stride, alignment, channel, endian and buffer-size boundary tests |
| Memory safety | Ownership/lifetime tests, sanitizers/Miri where applicable, fuzzing |
| Correctness | Golden fixtures and differential tests against reference implementation |
| Numeric behavior | Rounding, overflow, clamping, alpha and color-space fixtures |
| Python API | Exception mapping, object lifetime, GIL and concurrency tests |
| Packaging | Clean wheel build/install on each declared Python/OS/architecture target |
| Performance | Kernel-only and end-to-end timing, allocation/copy/FFI overhead |
| Regression | Fixed input hashes and expected output checksums/tolerances |

## Benchmark protocol
Record CPU, OS, compiler flags, Rust/Python/PyO3 versions, image dimensions/formats, warm-up, repetitions, thread settings, allocations, copies, and baseline implementation. Report distributions, not only a single best time. Keep correctness validation separate from benchmark timing.

## Open decisions
Pixel formats and color-space scope; initial kernel set; borrowed versus owned buffer API; GIL-release policy per operation; supported Python versions and wheel targets; benchmark acceptance thresholds.
