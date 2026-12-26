# DevOps Automation Engine — Domain Contracts and Verification

- Status: Proposed technical specification
- Related: 00-project-brief.md through 03-operations-runbook.md
- No command, schema, or runtime behavior here is implemented or verified.

## Domain model

| Concept | Responsibility | Invariant |
|---|---|---|
| Pipeline | Versioned user declaration | Supported schema version and stable identifier |
| Step | One declared unit of work | Unique ID and exactly one registered implementation |
| Dependency | Ordering constraint | References existing steps; graph is acyclic |
| Plan | Validated execution order | Contains no executable side effects |
| Run | One execution attempt | Unique run ID and explicit terminal outcome |
| StepResult | One step outcome | Distinguishes success, failure, skipped, cancelled, timed out |

## Pipeline semantics
Validate the complete document before starting any step. Reject unknown step types, duplicate IDs, missing dependencies, cycles, and unsupported schema versions. Produce deterministic topological order with documented tie-breaking. Dry-run performs validation and planning only; it must not spawn processes, mutate files, or resolve secrets. Begin sequentially; parallel scheduling requires a separate resource design. A failed dependency skips dependents unless an explicitly reviewed policy says otherwise. Retries are disabled by default; retry requires declared idempotency and safety. Cancellation stops new scheduling and requests cancellation of active work; document OS-specific process termination limits.

## Process execution contract
The adapter receives an argument vector, not a shell-concatenated command. Working directory, environment allowlist, stdin policy, stdout/stderr handling, timeout, and termination escalation are explicit. Pipeline input must never silently enable shell evaluation. Secrets use a documented injection mechanism and are redacted from reports.

## Error taxonomy

| Class | Example | Default behavior |
|---|---|---|
| Configuration | Invalid schema or graph | Reject before execution |
| Policy | Unregistered or disallowed step | Reject before execution |
| Execution | Non-zero process exit | Mark failed; no retry by default |
| Timeout | Step exceeds deadline | Terminate according to platform policy |
| Cancellation | User requests stop | Stop scheduling and cancel active work |
| Internal | Unexpected runner failure | Fail closed; preserve redacted diagnostic |

## Verification matrix

| Area | Required evidence |
|---|---|
| Parser/schema | Valid, malformed, unknown-version, oversized fixtures |
| Planner | Deterministic order, missing dependency, duplicate ID, cycle |
| Dry-run | Assert no child process and no filesystem mutation |
| Process adapter | Argument preservation, environment allowlist, working directory, exit codes |
| Resource bounds | Timeout, output cap, process count, cancellation and cleanup |
| Security | Shell injection, path traversal, secret redaction, unsafe step rejection |
| Recovery | Interrupted run report; no blind replay of non-idempotent steps |
| Packaging | Clean install and sample pipeline on every declared OS |

## Release evidence
Record tested commit, Python/runtime versions, OS, commands, results, and limitations. Claim platform support only after the same acceptance suite passes on each declared platform.

## Open decisions
Pipeline serialization and schema evolution; supported OS and process termination behavior; whether plugins are needed beyond a trusted registry; resource defaults selected from representative workloads.
