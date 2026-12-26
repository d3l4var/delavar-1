# Embedded Real-Time Controller — Operations Runbook

- Status: Proposed operational design; commands are not yet verified.

## Prerequisites
C or Rust; target, HAL, and RTOS selected during discovery. Pin exact toolchain, runtime, platform, and hardware dependencies during implementation.

## Build, configure, run
Publish commands only after testing from a clean environment. Document configuration, permissions, startup checks, graceful shutdown, and expected exit behavior.

## Secrets and diagnostics
Never commit credentials or log secret values. Record version/build metadata, relevant health/resource indicators, and correlation identifiers without collecting sensitive payloads by default.

## Deployment and rollback
Record artifact provenance, version pinning, supported target, upgrade compatibility, and rollback steps. Preserve a known-good artifact.

## Recovery and troubleshooting
Record board revision, programmer, toolchain, HAL, RTOS, and firmware hash. Verify target before flashing. Preserve known-good image and tested recovery/reflash steps.

## Operational readiness
- [ ] Clean-environment build/run procedure verified.
- [ ] Configuration and secret handling tested.
- [ ] Common failure cases documented from actual behavior.
- [ ] Upgrade and rollback procedure exercised.
- [ ] Backup/recovery documented if persistent state exists.
- [ ] Tested version, commit, and environment recorded.
