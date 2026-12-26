# Portfolio Roadmap

- Status: Proposed sequence; project order not approved
- Date: 2026-12-26

This roadmap describes lifecycle gates and candidate work, not calendar commitments. The previous numbered project order is a hypothesis only. No project enters implementation until its G0 exit criteria are met and its brief is accepted.

## Phase 0 — Discovery and selection

Complete the [portfolio discovery register](DISCOVERY_REGISTER.md) and the six project-specific discovery records.

For each candidate, validate a real user/consumer, concrete scenario, representative workload or hardware fixture, standalone value, credible alternatives, measurable success threshold, security/licensing/platform constraints, and technical feasibility.

Exit: evidence-backed G0 decision for each candidate: Accept for G1, Narrow and re-discover, Replace technology, or Defer/stop. Select the first implementation project by comparing user value, learning payoff, delivery risk, dependencies, maintenance cost, and reuse potential—not by language variety.

## Candidate project tracks

### DevOps Automation Engine
Candidate: safe local pipeline runner with typed step contracts, configuration validation, dry-run, bounded execution, and clear logs.
G0 focus: demonstrate a meaningful advantage over Make/Taskfile/ordinary scripts without rebuilding CI infrastructure.

### Business Rule Engine
Candidate: explainable rule evaluation with deterministic fixtures, rule versioning, and a narrow host adapter.
G0 focus: compare Prolog against host-language code and simpler expression/decision-table alternatives using a real policy fixture set.

### Distributed Compute Lab
Candidate: supervised single-node workers with explicit backpressure, delivery semantics, fault handling, and graceful shutdown.
G0 focus: select a representative job workload and compare OTP with a bounded process-pool baseline; calculator-only evidence is insufficient.

### Knowledge Graph Engine
Candidate: immutable triple/query primitives, import validation, bounded traversal, and provenance-aware results.
G0 focus: prove a real dataset/query need against SQL recursive queries or an existing graph library; do not assume a custom graph database.

### Image Compute Engine
Candidate: focused Rust kernels exposed through a small Python API.
G0 focus: profile a real Python bottleneck and compare equivalent end-to-end behavior against NumPy/Pillow/OpenCV/Numba/Cython alternatives.

### Embedded Real-Time Controller
Candidate: one-board sensor-to-actuator demonstrator with bounded queues and verified fault states.
G0 focus: identify board, peripherals, safe-state behavior, measurement equipment, and toolchain support before selecting C/Rust or an RTOS.

## Cross-project composition

Composition is a separate phase after at least two projects reach standalone acceptance and have stable, versioned interfaces. Select a real consumer scenario; define data ownership, protocol, authentication, retries, idempotency, observability, failure isolation, and measured resource cost.

Exit: end-to-end contract tests, measured operational cost, and an operational runbook.

## Reassessment rule

At every gate, compare user value, learning value, cost, risk, maintenance burden, and reuse potential. A candidate may be narrowed, replaced by an existing tool, deferred, or stopped. Do not integrate components merely to demonstrate communication.
