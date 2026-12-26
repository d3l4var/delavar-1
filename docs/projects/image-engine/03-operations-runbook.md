# Image Compute Engine — Operations Runbook

- Status: Proposed operational design; commands are not yet verified.

## Prerequisites
Rust core with Python bindings via PyO3/maturin. Pin exact toolchain, runtime, platform, and hardware dependencies during implementation.

## Build, configure, run
Publish commands only after testing from a clean environment. Document configuration, permissions, startup checks, graceful shutdown, and expected exit behavior.

## Secrets and diagnostics
Never commit credentials or log secret values. Record version/build metadata, relevant health/resource indicators, and correlation identifiers without collecting sensitive payloads by default.

## Deployment and rollback
Record artifact provenance, version pinning, supported target, upgrade compatibility, and rollback steps. Preserve a known-good artifact.

## Recovery and troubleshooting
Python workflows may need faster native kernels for repeated pixel operations. Pin Rust, Python, PyO3, and maturin versions. Build wheels only for tested targets. Validate dimensions before allocation. Publish artifact hashes and preserve previous wheels for rollback.

## Operational readiness
- [ ] Clean-environment build/run procedure verified.
- [ ] Configuration and secret handling tested.
- [ ] Common failure cases documented from actual behavior.
- [ ] Upgrade and rollback procedure exercised.
- [ ] Backup/recovery documented if persistent state exists.
- [ ] Tested version, commit, and environment recorded.
