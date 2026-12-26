# Documentation Standard

- Status: Proposed baseline
- Version: 0.3.0

## Required documents per project

### Project brief
Problem/context; rationale/value; target users/scenarios; goals and non-goals; scope/constraints; capabilities/exclusions; success metrics; acceptance outcomes; alternatives; open questions.

### Initial design
System context/boundary; domain concepts/invariants; component architecture/data flow; API/event contracts; data ownership/persistence; security/privacy; failure/recovery; deployment assumptions; trade-offs and decision records.

### Development plan
Milestones/dependencies; work breakdown/deliverables; coding conventions/repository layout; applicable unit, integration, contract, property, fuzz, and end-to-end tests; performance/security validation; CI gates; definition of done and release criteria.

### Operations runbook
Supported environments/prerequisites; build/configure/run/stop; configuration and secrets; deploy/upgrade; health/logs/metrics/diagnostics; backup/restore where state exists; incident response/troubleshooting; rollback/limitations.

### Domain contracts and verification
Domain entities and invariants; input/output semantics; error taxonomy; resource and lifecycle limits; security boundary; verification matrix; benchmark/hardware protocol where applicable; release evidence; unresolved decisions. This document makes proposals testable but does not silently approve them.

### Discovery and alternatives
Problem hypothesis and its evidence status; candidate user/consumer and concrete scenario; standalone deliverable; credible alternatives; differentiation test; feasibility spike; measurable outcome hypotheses; risks/constraints; open decisions; explicit G0 outcome. Mark unvalidated user, workload, performance, and market assumptions as hypotheses.

## Status labels
- Proposed: candidate direction, not approved.
- Accepted: reviewed, not necessarily implemented.
- Implemented: present in source code.
- Verified: supported by reproducible evidence.
- Deprecated: retained for history, no longer recommended.

Never describe planned commands, endpoints, performance, or deployments as working until verified. A completed discovery document does not mean G0 passed.

## Traceability and change control
Link requirements to milestones and acceptance tests. Link material architecture choices to ADRs. Record benchmark environment, inputs, commands, repetitions, and results. Record test outcomes and tested commit. Changes to scope, interfaces, persistence, security, compatibility, or deployment require documentation updates.

## Language and format
Canonical technical specifications and identifiers use English; concise Persian summaries may be added. Use Markdown and relative links. Diagrams should clarify a real decision or flow. Label pseudocode and unverified commands.

## Documentation-complete gate
All six documents exist, cross-reference one another, identify unresolved decisions, and provide testable acceptance criteria. This does not imply implementation or release readiness.
