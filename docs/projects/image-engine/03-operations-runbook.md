# Image Compute Engine — Operations and Maintenance Runbook

- Status: Proposed runbook; commands are templates until validated against the implemented package
- Initial operating mode: Python library with native extension; no service/daemon

## 1. Supported operating model

The extension is loaded into the host Python process. Python owns file I/O and orchestration. Rust performs only the documented compute kernels. There is no network listener, background service, or persistent state by default.

## 2. Toolchain and installation

Pin Rust stable toolchain, Python versions, PyO3/maturin versions, and build dependencies after G0. Document tested OS/architecture targets. Build and install in a clean virtual environment. Never infer support for an operating system from a successful local developer build.

## 3. Target commands (verify before publishing as executable)

- `python -m pip install .` — local source install, if the project packaging supports it.
- `maturin develop` — developer editable build.
- `maturin build --release` — release wheel build.
- `python -m pytest` — Python API tests.
- `cargo test --workspace` — Rust tests.
- `cargo clippy --workspace --all-targets -- -D warnings` — static checks.
- `cargo fmt --all -- --check` — formatting check.

These are proposed command shapes; exact workspace paths, flags, and environment setup must be validated in CI before being called supported procedures.

## 4. Runtime limits and configuration

Enforce maximum width, height, total pixels, channels, and byte length before allocation. Limits must be configurable only within safe upper bounds. Reject overflow and unsupported formats deterministically. Do not silently convert color spaces, channel order, dtype, or alpha representation.

## 5. Diagnostics

Record package version, native build metadata, operation name, input shape/format, duration, and safe error category. Avoid logging pixel data or file contents. Include optional diagnostic mode that does not alter semantics or disable safety checks.

## 6. Failure handling

| Failure | Expected behavior |
|---|---|
| Invalid shape/dtype/stride | Stable Python exception before native memory access |
| Buffer too short | Reject; no partial output |
| Checked-size overflow | Reject before allocation |
| Allocation failure | Controlled exception; process remains valid where runtime permits |
| Unsupported kernel parameter | Explicit validation error |
| Native panic | Never unwind across FFI; convert to controlled failure |
| Wheel/ABI mismatch | Import fails clearly; install supported wheel/source build |

## 7. Packaging, release, rollback

Build wheels in clean, pinned environments. Record commit, toolchain, target, artifact hash, and test result. Test import and one representative operation after installation. Keep previous known-good wheel and release notes. Roll back by reinstalling the previous compatible wheel. Do not replace a working environment without retaining a recovery artifact.

## 8. Security and supply chain

- No untrusted raw pointer or unchecked slice construction.
- Every unsafe block has a local safety proof.
- Validate dimensions/strides and cap allocations.
- Pin dependencies and review advisories/licenses.
- Build artifacts in controlled CI; avoid embedding secrets.
- Publish checksums and provenance.
- Treat Python buffer exporters as untrusted; enforce lifetime and mutability rules.

## 9. Troubleshooting

Capture Python/Rust/package versions, OS/architecture, wheel tag, operation, input shape/strides/dtype, sanitized exception, and minimal reproduction. Do not request private images if synthetic or blurred fixtures can reproduce the issue. Verify the installed wheel matches the intended target and artifact hash before debugging kernel behavior.

## 10. Operational readiness checklist

- [ ] Clean wheel build/install on every declared target.
- [ ] Import and representative operation smoke tests pass.
- [ ] Invalid buffers and oversized dimensions rejected safely.
- [ ] Ownership, mutation, and GIL behavior tested.
- [ ] Previous wheel and rollback procedure retained.
- [ ] Artifact hashes, commit, and toolchain recorded.
