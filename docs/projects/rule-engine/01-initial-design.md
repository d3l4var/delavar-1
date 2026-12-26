# Business Rule Engine — Initial Design

- Status: Proposed
- Related documents: 00-project-brief.md, 02-development-plan.md, 03-operations-runbook.md

## System boundary and architecture
Host API → validation → safe term mapper → Prolog runtime adapter → allowlisted decision predicates → explanation mapper. Load immutable reviewed bundles initially.

## Domain and interface contracts
Define stable input/output types, validation rules, error categories, versioning, and ownership boundaries before exposing a public interface. Do not leak implementation-specific types across language or service boundaries.

## Data and state
Start with the minimum state required by the use case. Document who owns each state element, its lifetime, consistency requirements, and recovery behavior. Add persistence only when justified.

## Security and reliability
Validate untrusted input; bound resource use; apply least privilege; redact secrets and sensitive payloads; make retries conditional on idempotency. Specify timeout, cancellation, overload, and partial-failure behavior.

## Trade-offs and deferred decisions
Conflict precedence and missing facts are ambiguous unless specified; unsafe term construction; query resource exhaustion; runtime binding compatibility.
Record decisions affecting public interfaces, persistence, security, or deployment in architecture decision records. Candidate languages and libraries remain proposals until compatibility and maintenance constraints are checked.

## Design acceptance
- [ ] Component responsibilities and data flow are unambiguous.
- [ ] Interface and error contracts are documented.
- [ ] Failure and security boundaries are reviewed.
- [ ] Deferred decisions are explicit.
