# Portfolio Discovery Register

- Status: Proposed discovery baseline; priority tracks selected for focused validation
- Date: 2026-12-26
- Scope: six candidate engineering projects
- Active priority: Knowledge Graph Engine (1), Image Compute Engine (2)
- Decision rule: no implementation starts solely because a technology is interesting.

## Purpose

This register turns the portfolio's G0 gate into a reviewable process. It compares the six candidates by problem value, standalone usefulness, learning value, technical risk, validation cost, and credible reuse potential. It does not claim that target users, demand, or performance benefits have already been validated.

## Evidence vocabulary

- **Known** — explicitly established in the current repository specification.
- **Hypothesis** — plausible but not yet supported by user research, a real workload, or an experiment.
- **Open decision** — requires an explicit choice or evidence before G1/G2.
- **Verified** — supported by a reproducible experiment or implementation evidence. No project currently has G0 validation marked Verified.

The six briefs are proposals. Their candidate languages, interfaces, and operating models are not accepted implementation decisions.

## Portfolio-wide discovery questions

1. Who is the first real user or consuming project, and what costly/repeated task do they have?
2. What is the smallest useful standalone deliverable, independent of the learning objective?
3. What existing tool/library solves the same problem adequately?
4. What capability is genuinely differentiated rather than a reimplementation of mature infrastructure?
5. What representative workload, data, platform, or hardware can validate the design?
6. What measurable outcome would justify maintenance cost?
7. What security, privacy, licensing, compatibility, and operational constraints apply?
8. What would cause the project to be stopped, narrowed, or replaced?

## Comparative assessment

Scores are provisional hypotheses on a 1–5 scale, not empirical measurements. Higher is better for standalone utility, learning value, and reuse potential; higher risk means more uncertainty/effort.

| Candidate | Standalone utility | Learning value | Reuse potential | Delivery risk | Main evidence gap |
|---|---:|---:|---:|---:|---|
| DevOps Automation Engine | 4 | 4 | 4 | 3 | Differentiation from existing task runners |
| Business Rule Engine | 4 | 5 | 4 | 4 | Real rule workload and precise semantics |
| Distributed Compute Lab | 3 | 5 | 3 | 4 | Workload beyond toy arithmetic |
| Knowledge Graph Engine | 3 | 5 | 4 | 4 | Dataset/query need and RDF/tool alternatives |
| Image Compute Engine | 4 | 4 | 4 | 3 | Kernel selection and measurable bottleneck |
| Embedded Real-Time Controller | 3 | 5 | 2 | 5 | Board, scenario, equipment, safety envelope |

These ratings are discussion aids only. Do not calculate a final roadmap from them until evidence is collected. The active priority order below reflects the project owner's current focus, not a claim that the scores prove one project is objectively superior.

## Active priority decision — 2026-12-26

1. **Knowledge Graph Engine — priority 1.** First validate a real graph dataset and query workflow. Compare recursive SQL and established graph/RDF tooling before accepting a custom immutable core. The first spike is intentionally limited to triple validation, pattern matching, provenance retention, and bounded traversal.
2. **Image Compute Engine — priority 2.** First profile an actual Python image workload. Compare established Python/native alternatives before accepting Rust/PyO3. The first spike is one equivalent kernel with golden fixtures and end-to-end measurements.
3. DevOps Automation Engine, Business Rule Engine, Distributed Compute Lab, and Embedded Real-Time Controller are deferred from active implementation priority.

This order changes work focus only. Both priority projects remain G0 pending. See [Priority Engineering Tracks](PRIORITY_TRACKS.md) for detailed discovery tasks and exit criteria.

## Proposed G0 validation sequence

### Gate A — use-case validation

For each project, write one primary user story, one concrete scenario, representative inputs, expected output, and a baseline alternative. Prefer an actual consumer in the user's own workflow or an identified external user over an invented persona.

### Gate B — feasibility spike

Run the smallest experiment capable of invalidating the central technical assumption. For Knowledge Graph, use a real fixture to test graph semantics, provenance, pattern matching, and bounded traversal against a baseline. For Image Compute, profile a real bottleneck and test one equivalent Rust/Python kernel including buffer ownership and FFI overhead. Other projects retain their project-specific discovery plans.

### Gate C — decision

Choose one of: **Accept for G1**, **Narrow and re-discover**, **Replace technology**, or **Defer/stop**. Record rationale, evidence, owner, and review trigger in an ADR or this register.

## Repository workflow evidence — 2026-12-26

A read-only audit inspected the connected GitHub repositories `d3l4var/yadavar` and `d3l4var/baaravar`.

- Yadavar has language-native package scripts, an explicit local deployment script, a separate migration drill, and a purpose-built live scenario audit. The scripts encode deployment and data-safety semantics that should not be hidden behind a generic runner.
- Baaravar has a substantial root Makefile for local developer operations and a GitHub Actions workflow for Go race tests, frontend/E2E, desktop smoke testing, package verification, and secret scanning.
- A search for a Clipavar repository under the connected `d3l4var` account returned no result. This is an access/discovery gap, not evidence that Clipavar lacks automation.

### DevOps Automation Engine decision

**Narrow and defer; G0 not passed.** These repositories prove that automation is useful, but they do not prove a gap in existing tools. Make, package scripts, shell, and GitHub Actions already cover the inspected use cases. No generic DAG runner should be implemented until a concrete workflow demonstrates measurable shortcomings in those alternatives.

Detailed evidence and source links: [DevOps Automation Engine discovery](projects/devops-engine/05-discovery-and-alternatives.md).

## Project discovery records

- [DevOps Automation Engine](projects/devops-engine/05-discovery-and-alternatives.md)
- [Business Rule Engine](projects/rule-engine/05-discovery-and-alternatives.md)
- [Distributed Compute Lab](projects/distributed-compute/05-discovery-and-alternatives.md)
- [Knowledge Graph Engine](projects/knowledge-graph/05-discovery-and-alternatives.md)
- [Image Compute Engine](projects/image-engine/05-discovery-and-alternatives.md)
- [Embedded Real-Time Controller](projects/embedded-controller/05-discovery-and-alternatives.md)

## Exit criteria for G0

- [ ] Primary user/consumer and scenario identified from evidence.
- [ ] Representative workload or hardware fixture exists.
- [ ] At least two credible alternatives compared.
- [ ] Standalone value and measurable success threshold agreed.
- [ ] Technology feasibility spike completed or explicitly waived with rationale.
- [ ] Security, licensing, platform, maintenance, and operational constraints reviewed.
- [ ] Scope/non-goals and stop conditions accepted.
- [ ] Open decisions have owners and decision triggers.
- [ ] G0 outcome recorded; only then may the project enter G1.
