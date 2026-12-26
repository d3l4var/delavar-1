# Image Compute Engine — Project Brief

- Document status: Approved as a discovery/requirements baseline; implementation scope remains gated
- Project status: G0 pending
- Priority: 2
- Candidate core: safe Rust; Python API via PyO3/maturin
- Last reviewed: 2026-12-26

## 1. Executive definition

Build a focused native compute library for one or two image-processing kernels that are proven bottlenecks in an existing Python workflow. Python owns orchestration and file I/O; Rust owns the selected compute operations. The first release is a small library, not a general image framework or codec suite.

## 2. Problem statement and validation status

Some Python image workflows may spend material time or memory in pixel-level operations. A Rust implementation could improve throughput or memory behavior, but copies, allocations, Python/native boundary costs, packaging, and thread behavior may erase the benefit.

This is a hypothesis. No kernel, image format, workload, or performance target is validated yet.

## 3. Intended users and outcome

Candidate user: a Python developer with a repeatable image pipeline and a profiled computational bottleneck. The first workflow and actual representative input must be supplied or discovered before implementation.

Expected outcome: identical documented pixel semantics with a measurable end-to-end improvement or another agreed benefit (latency, memory, determinism).

## 4. Product scope

### Candidate first-release capabilities
- Strict image dimensions, channel, component, stride, and buffer validation.
- One or two deterministic kernels selected from a measured workload.
- Safe Rust implementation with a narrow PyO3 API.
- Explicit copy/borrow/mutate/allocate behavior.
- Stable Python exceptions for invalid input and native failures.
- Golden and differential tests against a Python reference.
- Reproducible wheels for a declared Python/OS/architecture matrix.

### Explicit non-goals
- General-purpose image editor, GUI, image catalog, or workflow orchestration.
- Reimplementation of mature codecs or broad OpenCV/Pillow feature sets.
- GPU acceleration, distributed processing, or automatic parallelization by default.
- Unsafe zero-copy API unless a real requirement and safety proof justify it.
- Support for every image format, bit depth, channel order, or color space.

## 5. Candidate technology and boundary

Rust is preferred for the native core only if profiling and alternatives comparison justify FFI. PyO3/maturin are candidates for the Python boundary and wheel build. NumPy, Pillow, OpenCV, Numba, Cython, and existing Rust crates must be considered before selecting a custom kernel.

Initial safe boundary may require contiguous HWC uint8 buffers; arbitrary NumPy strides, other dtypes, planar layouts, and zero-copy mutation are open decisions. Do not claim support until tested.

## 6. Success measures

- Exact or explicitly tolerance-bounded equivalence to a reference implementation.
- Invalid dimensions/strides/buffer sizes fail safely before pointer access or large allocation.
- End-to-end improvement on the actual workflow meets an agreed threshold, or a separately measured memory/latency benefit is accepted.
- Copy count, allocation behavior, GIL policy, and mutation semantics are documented.
- Clean wheel build/install is reproducible for every declared target.

Numeric targets remain open until workload profiling.

## 7. Constraints and risks

Memory safety, pixel/color semantics, integer overflow, aliasing, GIL release, parallelism, ABI/wheel support, and dependency licenses are critical. Safe Rust is mandatory by default; unsafe code requires a local safety argument and dedicated tests.

## 8. Acceptance and governance

G0 requires an actual Python workload, profile evidence, baseline, exact kernel semantics, alternatives comparison, golden fixtures, a minimal PyO3 spike, end-to-end measurements, and an agreed benefit threshold. Only then is a production implementation authorized.

## 9. Open decisions

- Which pipeline and kernel are actually slow?
- Which pixel formats/color spaces and numeric semantics are required?
- Contiguous-only versus arbitrary-stride input?
- Borrowed, copied, mutated, or newly allocated output?
- Python and OS/architecture support matrix?
- Rust/PyO3 versus Numba/Cython/existing native library?
- What benefit justifies the long-term packaging and binding burden?
