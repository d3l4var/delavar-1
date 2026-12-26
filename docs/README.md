# Documentation map

## Portfolio-level documents
- [Portfolio charter](PORTFOLIO_CHARTER.md) — mission, rationale, boundaries, and governance.
- [Portfolio roadmap](PORTFOLIO_ROADMAP.md) — lifecycle gates and current focus.
- [Priority tracks](PRIORITY_TRACKS.md) — Knowledge Graph first, Image Compute second; discovery, spike plans, and G0 evidence.
- [Discovery register](DISCOVERY_REGISTER.md) — G0 evidence framework, comparative assessment, validation sequence, and project discovery links.
- [Composition architecture](COMPOSITION_ARCHITECTURE.md) — constraints for future cross-project reuse and integration.
- [Documentation standard](DOCUMENTATION_STANDARD.md) — required content, status labels, and change control.
- [Project document template](templates/PROJECT_DOCUMENT_TEMPLATE.md) — reusable structure.

## Priority project handbooks

Each priority project has eight documents (`00`–`07`): brief, architecture, development/verification, operations, domain contracts, discovery/alternatives, decision history, and a dedicated G0 execution artifact. The G0 artifacts make evidence collection reproducible; they do not imply that either gate has passed.

| Project | Priority | Status | Handbook and G0 execution artifact |
|---|---:|---|---|
| Knowledge Graph Engine | 1 | G0 pending; discovery first | [knowledge-graph](projects/knowledge-graph/) · [decision log](projects/knowledge-graph/06-decision-log.md) · [G0 experiment playbook](projects/knowledge-graph/07-g0-experiment-playbook.md) |
| Image Compute Engine | 2 | G0 pending; discovery first | [image-engine](projects/image-engine/) · [decision log](projects/image-engine/06-decision-log.md) · [G0 workload capture](projects/image-engine/07-g0-workload-capture.md) |

## Remaining project documentation

The other four candidate projects retain their initial six-document proposals and remain deferred from active implementation priority.

| Project | Current focus | Directory |
|---|---|---|
| DevOps Automation Engine | Deferred | [devops-engine](projects/devops-engine/) |
| Business Rule Engine | Deferred | [rule-engine](projects/rule-engine/) |
| Distributed Compute Lab | Deferred | [distributed-compute](projects/distributed-compute/) |
| Embedded Real-Time Controller | Deferred | [embedded-controller](projects/embedded-controller/) |

## Lifecycle and status rules

Read the discovery record before accepting implementation scope. Both priority projects remain at G0: a complete handbook or experiment template does not prove a workload, pass a feasibility test, or authorize production implementation. G0 requires accepted real inputs, alternatives comparison, explicit domain/buffer decisions, reproducible spike evidence, and accepted success thresholds. Synthetic fixtures are for algorithm and boundary testing only; they cannot stand in for the consumer's workload. Update the runbook only with commands and procedures verified against an actual implementation.
