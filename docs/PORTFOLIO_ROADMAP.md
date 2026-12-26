# Portfolio Roadmap

- Status: Proposed sequence
- Date: 2026-12-26

This is an ordering proposal, not a calendar commitment.

## Phase 0 — Documentation and discovery
Review all briefs for user value, scope, feasibility, licensing, platform assumptions, and repository boundaries.
Exit: each brief is accepted and open questions are recorded.

## Phase 1 — DevOps Automation Engine
Build a safe local pipeline runner with typed step contracts, configuration validation, dry-run, bounded execution, and clear logs.
Exit: deterministic tests, sample pipeline, extension contract, safe failure behavior.

## Phase 2 — Business Rule Engine
Build explainable rule evaluation with deterministic fixtures, rule versioning, and a narrow host adapter.
Exit: semantics and conflict behavior documented; scenario and boundary tests pass.

## Phase 3 — Distributed Compute Lab
Explore Actor Model, supervision, delivery semantics, backpressure, worker lifecycle, and graceful shutdown.
Exit: load and fault-injection tests with measured throughput, latency, and recovery.

## Phase 4 — Knowledge Graph Engine
Build immutable triple/query primitives, import validation, bounded traversal, and explainable results.
Exit: query semantics, graph invariants, sample dataset, and performance profile documented.

## Phase 5 — Image Compute Engine
Build a Rust processing core and Python binding; compare against an equivalent Python/NumPy baseline.
Exit: packaging, memory/error boundary tests, reproducible benchmarks, supported-platform matrix.

## Phase 6 — Embedded Real-Time Controller
Select a board or emulator after defining timing, memory, I/O, and safety constraints.
Exit: timing evidence, fault-safe behavior, hardware/emulator procedure, reproducible firmware build.

## Phase 7 — Composition demonstrator
Select a real scenario requiring at least two accepted components. Define data ownership, protocol, authentication, retries, idempotency, observability, and failure isolation.
Exit: end-to-end contract tests, measured resource cost, and operational runbook.

At each phase boundary, compare learning value, user value, cost, risk, and reuse potential. Do not integrate components merely to demonstrate communication.
