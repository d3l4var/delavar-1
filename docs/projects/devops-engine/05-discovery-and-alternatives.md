# DevOps Automation Engine — Discovery and Alternatives

- Status: Proposed discovery plan; repository evidence reviewed
- Gate: G0 — not passed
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

## Repository workflow audit — 2026-12-26

This is a read-only inspection of the repositories visible through the connected GitHub account. It establishes repository facts, not execution/test results.

### Yadavar

- `backend/package.json` already defines `typecheck`, `lint`, `test`, `test:e2e`, and a `test:all` composition.
- `frontend/package.json` defines `build`, `typecheck`, and Playwright E2E commands.
- `scripts/deploy-local.sh` performs lockfile-aware dependency installation, Prisma generation, backend typecheck/build, frontend build, service restart, and HTTP health checks. It deliberately does not apply migrations.
- `scripts/deploy.sh` delegates to the canonical local deploy script; separate provisioning/sync scripts are documented for initial setup.
- `scripts/migration-drill.sh` creates a scratch database, applies migrations around representative data, and checks row preservation.
- `scripts/scenario-audit.mjs` is a purpose-built end-to-end journey runner against a live deployment; it creates a throwaway account, exercises product flows, records per-journey outcomes, and exits non-zero on failure.

Evidence links:
- [Backend package scripts](https://github.com/d3l4var/yadavar/blob/main/backend/package.json)
- [Frontend package scripts](https://github.com/d3l4var/yadavar/blob/main/frontend/package.json)
- [Local deployment script](https://github.com/d3l4var/yadavar/blob/main/scripts/deploy-local.sh)
- [Scenario audit](https://github.com/d3l4var/yadavar/blob/main/scripts/scenario-audit.mjs)
- [Migration drill](https://github.com/d3l4var/yadavar/blob/main/scripts/migration-drill.sh)

Interpretation: there is real automation, but it is intentionally domain- and environment-specific. The current evidence does not show that a generic DAG runner would improve it; a generic wrapper could obscure important safety decisions such as migration separation, deployment target, and health verification.

### Baaravar

- The root `Makefile` provides named local tasks for Go build, frontend build, serve, unit/race tests, browser E2E, vet/format checks, migration, health, backup, release, desktop build, packaging, and cleanup.
- `.github/workflows/ci.yml` already orchestrates multiple CI jobs: Go race tests, frontend build and browser E2E, desktop smoke testing under Xvfb, package build/install/health verification, and secret scanning.
- `frontend/package.json` exposes its own build, Jalali date check, and Playwright E2E scripts.

Evidence links:
- [Makefile](https://github.com/d3l4var/baaravar/blob/main/Makefile)
- [CI workflow](https://github.com/d3l4var/baaravar/blob/main/.github/workflows/ci.yml)
- [Frontend package scripts](https://github.com/d3l4var/baaravar/blob/main/frontend/package.json)

Interpretation: Make plus GitHub Actions already cover local task discovery and hosted orchestration. The pipeline is complex, but the inspected configuration does not establish a missing generic execution engine. Reimplementing it would add another layer to maintain.

### Clipavar availability limitation

A repository search for `clipavar` under the connected `d3l4var` GitHub account returned no repository. This is an access/discovery limitation, not evidence that the project has no automation. No conclusions about Clipavar's actual workflow are included in this audit.

## Evidence-based assessment

The inspected repositories demonstrate repeated automation needs, but they currently use established primitives effectively:
- package scripts for language-specific tasks;
- Make for discoverable local commands;
- shell scripts for deployment and operational procedures;
- GitHub Actions for hosted CI and multi-job orchestration;
- purpose-built scenario and migration drills where domain-specific semantics matter.

No verified pain point currently justifies replacing or wrapping these mechanisms with a custom general-purpose task runner. In particular, there is no evidence yet that a typed DAG, universal step contract, or custom process supervisor would reduce maintenance or improve safety in these repositories.

## Provisional G0 decision

**Narrow and defer the general-purpose runner. G0 is not passed.**

Do not start a production implementation or introduce a new configuration language now. Preserve the learning objective as a bounded comparative spike only if a concrete unmet need appears. A future proposal must identify a specific workflow that cannot be handled cleanly by Make/Taskfile, package scripts, existing CI, or a small domain-specific script, and must show measurable improvement in authoring cost, failure diagnosis, safety, or portability.

The next useful evidence is a workflow audit of Clipavar after its canonical GitHub repository/access is identified, plus a user-confirmed recurring cross-repository task that is genuinely painful today.

## Open decisions

- Which actual repository/workflow is the first consumer?
- Is the goal a CLI, embeddable Python library, or both? Start with one.
- Which OS targets must be supported?
- Which existing runner is the baseline?
- Is parallel execution needed by the first real workload? Current design defers it.
- What is the minimum useful plugin/extension boundary, if any?

## G0 outcome

**Pending / not passed.** The current repository audit supports deferring a generic runner. Reopen only when a specific unmet workflow and measurable advantage over existing tools are demonstrated.
