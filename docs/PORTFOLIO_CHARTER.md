# Portfolio Charter

- Status: Proposed baseline
- Version: 0.2.0
- Last reviewed: 2026-12-26

## Rationale and mission
This portfolio creates working engineering assets, not disconnected tutorials. Each project explores one or more programming paradigms through a useful problem and produces a component that can be reused, adapted, or composed into a larger system.

## Outcomes
1. Develop practical competence across imperative, object-oriented, functional, logic, scripting, and concurrent programming.
2. Produce independently runnable and maintainable software.
3. Capture reusable patterns, libraries, services, interfaces, and operational practices.
4. Compare trade-offs using tests and measurements rather than language preference.
5. Integrate projects only where a real use case justifies the added complexity.

## Boundaries
In scope: six proposed project tracks in the root README, their specifications, implementations, tests, benchmarks, examples, and operational documentation.

Out of scope until separately approved: mandatory microservices, shared database, universal runtime, premature cross-project coupling, and claims that proposed components are production-ready.

## Lifecycle gates
- G0 Discovery: problem, users, use cases, alternatives, constraints, value.
- G1 Brief: measurable goals, non-goals, scope, acceptance outcomes.
- G2 Design: domain model, architecture, interfaces, risks, technical decisions.
- G3 Build ready: milestones, test plan, quality gates, operational plan.
- G4 Standalone acceptance: reproducible build, tests, security checks, documented usage.
- G5 Reusable release: stable interface, versioning, examples, compatibility policy.
- G6 Integration acceptance: consumer use case, contract tests, failure handling, security, measured operational cost.

No gate may be skipped silently. Exceptions require a recorded decision.

## Principles
Independent by default; integrated by evidence. Standardize boundaries, not internal technologies. Prefer functional cores and imperative shells where useful. Use least privilege, secure defaults, reproducible builds, observable behavior, bounded resources, and explicit failure semantics. Performance claims require reproducible benchmarks.

## Repository strategy
This repository coordinates the portfolio and holds canonical documentation. Implementations may live here or in independent repositories, decided per project through an architecture decision record. Avoid duplicated source code. Cross-project integration follows [Composition Architecture](COMPOSITION_ARCHITECTURE.md) and does not create a shared deployment requirement.

## Status vocabulary
Proposed, Accepted, Implemented, Verified, Deprecated. A proposal is not an implementation fact.

## Success measures
All five project documents reviewed before implementation; standalone acceptance for each project; documented reusable interfaces; reproducible benchmarks where relevant; integrations covered by contract and failure tests; no unresolved critical security/data-loss issue at release; docs match code and deployment.
