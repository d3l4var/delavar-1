# Portfolio Composition Architecture

- Status: Proposed design constraints
- Version: 0.1.0
- Scope: Cross-project interoperability; not a deployment mandate

## Purpose
Define how independently accepted projects may exchange capabilities without forcing a shared runtime, repository layout, database, programming language, or deployment topology. Composition is justified only by a concrete consumer scenario that cannot be served more simply by a library call or direct adapter.

## Composition eligibility
A project may be considered for supported composition only after it has passed standalone acceptance (G4), published a versioned interface and compatibility policy (G5), documented ownership/security/failure/resource boundaries, and supplied reproducible contract tests plus a minimal consumer example. Experimental prototypes must be labelled experimental.

## Integration selection hierarchy
Choose the least complex boundary that meets the use case:
1. In-process library/API call where lifecycle and trust boundaries are shared.
2. Local subprocess/CLI when isolation or language-runtime separation is useful.
3. Local IPC only when independently managed processes are required.
4. Network service only when independent deployment, remote access, or scaling is demonstrated to be necessary.

A broker, service mesh, container platform, shared database, or distributed transaction coordinator is never a default requirement.

## Neutral contract envelope
For cross-process contracts, consider a transport-neutral envelope containing:
- contract name and major version;
- unique message ID;
- correlation ID and optional causation ID;
- producer component identity;
- UTC creation timestamp with documented clock assumptions;
- versioned domain payload;
- explicit allowlisted context metadata.

This is a proposal, not a mandatory wire format. A simpler in-process API should remain simple.

## Contract rules
- Define schemas and semantic invariants, not only field names.
- Distinguish invalid input, rejected business decisions, transient infrastructure failures, permanent failures, and unknown outcomes.
- Specify additive/optional/breaking change rules and reject unsupported major versions explicitly.
- Version public contracts independently of internal implementation versions.
- Bound payload size, execution time, concurrency, queue depth, and traversal/work limits where relevant.
- Never expose language-specific runtime objects as cross-project contracts.
- Treat all incoming payloads as untrusted, including internal messages.

## Reliability semantics
For each composed operation, document sync/async behavior, duplicate possibility, idempotency scope and retention, retryable error classes, retry budget/backoff/deadline, cancellation, timeout behavior, in-flight work during shutdown, and durability across restart. Do not claim exactly-once processing without end-to-end evidence. Prefer explicit at-most-once or at-least-once semantics with idempotent handling.

## Security and data ownership
Each component owns its internal state and defines accepted/returned data. Consumers receive only minimum required data. Select authentication, authorization, secret distribution, encryption, retention, and audit controls from the threat model. A correlation ID is not an authorization credential. Avoid shared writable databases; use owner-controlled APIs.

## Observability
Propagate correlation context across boundaries. Record component/contract version, operation, outcome class, duration, and bounded resource indicators. Redact secrets and sensitive payloads. Define end-to-end tracing and incident ownership.

## Composition decision record
Before implementation, record the consumer scenario and user value; accepted component versions; why a simpler integration is insufficient; schemas and data ownership; authentication/authorization; delivery, timeout, retry, idempotency and cancellation semantics; failure isolation and recovery; topology and operating cost; contract/integration/failure tests; rollback and compatibility strategy.

## Acceptance gate
Accept composition only when standalone component tests remain green, provider/consumer contract tests pass, duplicate/timeout/partial-failure behavior is demonstrated, security boundaries are tested, operational ownership is explicit, and the end-to-end scenario is reproducible. Integration does not waive standalone release requirements.
