# Image Compute Engine — Development Plan

- Status: Proposed

## Milestones
1. **M1 — Pixel format, stride, ownership contract.** Deliver implementation, tests, documentation, and evidence.
2. **M2 — Rust core and validated buffer model.** Deliver implementation, tests, documentation, and evidence.
3. **M3 — PyO3 binding and exception mapping.** Deliver implementation, tests, documentation, and evidence.
4. **M4 — Golden/property/fuzz correctness tests.** Deliver implementation, tests, documentation, and evidence.
5. **M5 — End-to-end benchmarks and allocation analysis.** Deliver implementation, tests, documentation, and evidence.
6. **M6 — Maturin packaging and platform matrix.** Deliver implementation, tests, documentation, and evidence.

## Test strategy
Rust unit/property tests; Python API tests; golden fixture comparisons; malformed buffer fuzzing; kernel and end-to-end benchmarks.

## Quality gates
- [ ] Correctness and invalid-input cases pass.
- [ ] Resource and failure boundaries are tested.
- [ ] Build/test commands are verified on declared platforms.
- [ ] Performance or timing claims have reproducible evidence.
- [ ] Documentation matches implemented behavior.

## Definition of done
A milestone is complete only when code, tests, documentation, and verification evidence are committed. A reusable release also requires a versioned interface, examples, compatibility policy, and release notes.
