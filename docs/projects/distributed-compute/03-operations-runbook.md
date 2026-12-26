# Distributed Compute Lab — Operations Runbook

- Status: Proposed operational design; commands and runtime behavior are not yet verified.

## Supported environment and prerequisites
Elixir/Erlang OTP; bounded Go comparison if useful. Exact versions, operating systems, hardware targets, and external dependencies must be pinned and verified during implementation. Do not infer platform support from a successful local build.

## Build, configure, run, and stop
Publish exact commands only after they have been tested from a clean environment. Document required configuration, defaults, permissions, startup checks, graceful shutdown, and expected exit behavior.

## Configuration and secrets
Maintain a complete configuration reference. Never commit credentials or log secret values. Validate configuration at startup and fail closed for security-sensitive settings.

## Observability and diagnostics
Define useful structured events, version/build metadata, health or readiness checks where applicable, resource indicators, and correlation identifiers. Avoid collecting sensitive payloads by default.

## Deployment, upgrade, and rollback
Document artifact provenance, version pinning, upgrade compatibility, rollback procedure, and known limitations. Hardware and native artifacts must identify their exact target/platform.

## Recovery and troubleshooting
Expose readiness and queue/restart metrics. Bound worker count and queue capacity. Document in-flight request behavior. Do not claim durable recovery without persistent queue and replay semantics.

## Operational readiness checklist
- [ ] Clean-environment build and run procedure verified.
- [ ] Configuration and secret handling tested.
- [ ] Diagnostics and common failure cases documented from actual behavior.
- [ ] Upgrade and rollback procedure exercised.
- [ ] Backup/recovery documented if persistent state exists.
- [ ] Tested version, commit, and environment recorded.
