# Image Compute Engine — Project Brief

- Status: Proposed
- Candidate technology: Rust core with Python bindings via PyO3/maturin

## Rationale and purpose
Create a high-performance image-processing library with a safe native core and a convenient Python interface.

## Goals and capabilities
Implement focused pixel kernels; expose stable Python functions; validate dimensions, channels, strides, and buffer sizes; compare correctness and performance with a Python/NumPy baseline.

## Scope and non-goals
The first release is intentionally narrow. It is not a general-purpose platform. Additional languages, persistence, distributed deployment, and extensibility require a validated use case.

## Success measures
Pixel correctness against reference fixtures; safe malformed-buffer handling; reproducible wheels for declared targets; benchmarks include FFI and allocation overhead.

## Risks and open questions
Define color-space and rounding semantics; buffer ownership/copy behavior; safe FFI error handling; choose formats and operations after profiling.
