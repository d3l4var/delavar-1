# Portfolio Discovery Register

- Status: Proposed discovery baseline; first repository workflow evidence added
- Date: 2026-12-26
- Scope: six candidate engineering projects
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

These ratings are discussion aids only. Do not calculate a final roadmap from them until evidence is collected.

## Proposed G0 validation sequence

### Gate A — use-case validation
For each project, write one primary user story, one concrete scenario, representative inputs, expected output, and a baseline alternative. Prefer an actual consumer in the user's own workflow or an identified external user over an invented persona.

### Gate B — feasibility spike
Run the smallest experiment capable of invalidating the central technical assumption. Examples: process isolation and dry-run for DevOps; safe Prolog binding and timeout for rules; mailbox/backpressure behavior for actors; graph traversal against a real fixture; Rust/Python buffer ownership and equivalent-kernel benchmark; board/toolchain bring-up and timing instrumentation for embedded.

### Gate C — decision
Choose one of: **Accept for G1**, **Narrow and re-discover**, **Replace technology**, or **Defer/stop**. Record rationale, evidence, owner, and review trigger in an ADR or this register.

## Preliminary sequencing hypothesis

The current roadmap order is not yet validated. A sensible first comparison is DevOps Automation Engine versus Image Compute Engine: both can produce useful standalone artifacts and have relatively bounded first experiments. Rule Engine has strong paradigm-learning value but depends on a concrete policy domain. Distributed Compute and Knowledge Graph should first replace toy-only framing with representative workloads. Embedded should remain deferred until a specific board, scenario, and test setup are available.

This is not an approval to start any of them. The first implementation candidate is selected only after Gate A and a feasibility spike.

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
