# DevOps Automation Engine — Discovery and Alternatives

- Status: Proposed discovery plan
- Gate: G0 — not yet passed
- Related: 00-project-brief.md through 04-domain-contracts-and-verification.md; ../../DISCOVERY_REGISTER.md

## Problem hypothesis

Small engineering teams and individual developers repeatedly run ordered local validation/build/release steps. Ad-hoc shell scripts can become opaque, platform-specific, difficult to dry-run, and inconsistent in failure reporting.

**Hypothesis, not validated fact:** a compact, typed, declarative local pipeline runner could reduce duplicated glue while making execution plans and failure states easier to inspect.

## Candidate user and first scenario

Candidate user: a developer maintaining one or more repositories with repeatable local checks. Candidate scenario: validate a pipeline definition, print the execution plan without side effects, then run a small sequence such as format → lint → test → package.

The primary user and actual repository/workload must be identified before G1. Do not assume this should replace an existing CI platform.

## Standalone deliverable

A local CLI/library that parses a versioned pipeline file, validates a dependency DAG, renders a deterministic plan, and executes a small allowlisted set of process steps with bounded time and explicit exit/error reporting.

## Alternatives

| Alternative | Strength | Why build/why not |
|---|---|---|
| Shell/Make/just/Taskfile | Mature, low setup, widely understood | Prefer these unless typed validation, plan inspection, or structured results solve a demonstrated gap |
| Existing CI (GitHub Actions, GitLab CI, etc.) | Hosted automation, integrations, secrets and artifacts | Not a substitute for fast local deterministic planning; avoid rebuilding hosted CI |
| Python scripts | Flexible and easy to customize | Can be sufficient; a runner is justified only if shared schema, validation, safety, and reporting add value |
| Custom runner | Full control over contracts and safety | Adds maintenance, process portability, config evolution, and security burden |

## Differentiation test

The project must demonstrate at least one concrete advantage over a small Make/Taskfile/Python baseline: pre-execution DAG validation, reliable no-side-effect dry-run, normalized structured results, or reusable typed step contracts. If not, adopt an existing tool and retain the learning as a small comparative study.

## Feasibility spike

1. Define a tiny schema with 3–5 step types and explicit working directory/environment policy.
2. Parse and validate missing dependencies, cycles, duplicate IDs, invalid fields, and unsupported versions.
3. Produce a deterministic plan.
4. Prove dry-run performs no process or filesystem mutation.
5. Execute a harmless command with timeout, cancellation, non-zero exit, and secret-redaction tests.
6. Compare authoring and maintenance cost against Make/Taskfile for the same sample.

## Metrics and acceptance hypotheses

- Invalid graph/config is rejected before any step starts.
- Dry-run has zero process execution and zero filesystem mutation.
- Every execution ends in an explicit terminal state; timeout and cancellation are distinguishable from command failure.
- Resource limits and environment inheritance are explicit.
- A sample project can be described without shell glue duplicating runner behavior.

Thresholds for startup overhead, config complexity, and supported platforms remain open until the sample workload is selected.

## Risks and constraints

Executable configuration is a code-execution boundary. Default to trusted local definitions, explicit executable allowlists, controlled environment inheritance, bounded output, process-tree termination, and no implicit secret interpolation. Retries must be opt-in and limited to steps declared idempotent. Cross-platform process semantics need separate evidence.

## Open decisions

- Which actual repository/workflow is the first consumer?
- Is the goal a CLI, embeddable Python library, or both? Start with one.
- Which OS targets must be supported?
- Which existing runner is the baseline?
- Is parallel execution needed by the first real workload? Current design defers it.
- What is the minimum useful plugin/extension boundary, if any?

## G0 outcome

**Pending.** Accept only after a real workflow is selected, alternatives are benchmarked for authoring/maintenance, and the safety spike passes. Otherwise narrow to a reusable validation/planning library or stop.
