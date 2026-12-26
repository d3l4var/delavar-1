# Business Rule Engine — Discovery and Alternatives

- Status: Proposed discovery plan
- Gate: G0 — not yet passed
- Related: 00-project-brief.md through 04-domain-contracts-and-verification.md; ../../DISCOVERY_REGISTER.md

## Problem hypothesis

Policy decisions are often encoded as nested conditionals across application services. This can make policy changes difficult to review, test, version, explain, and audit.

**Hypothesis, not validated fact:** a constrained logic-based evaluator can make a selected policy domain more explicit and explainable than ordinary application conditionals.

## Candidate user and first scenario

Candidate users: maintainers of a domain application with policies that change independently of core workflow code. Candidate scenarios include eligibility, discount qualification, routing, or compliance checks. These are examples only; select one actual policy domain and obtain representative rules before design approval.

## Standalone deliverable

A deterministic library/CLI that loads an immutable, versioned rule bundle; accepts typed facts; evaluates named, allowlisted decisions; and returns a structured outcome plus stable rule-ID explanations. No general-purpose rule authoring UI or remote rule service in the first release.

## Alternatives

| Alternative | Strength | Why build/why not |
|---|---|---|
| Plain application code | Simple, debuggable, no runtime bridge | Best choice for small/stable policies; compare against it first |
| Decision tables / DMN tools | Business-readable tabular policy and established tooling | Prefer when non-developers must author or govern rules |
| JSONLogic / CEL / expression evaluator | Constrained expressions, often easier embedding | Prefer for simple predicates and safe expression evaluation |
| Drools or another mature rules platform | Rich agenda, rule lifecycle, integrations | Prefer when the domain needs mature enterprise rule management |
| Prolog core | Logic relations, unification, declarative inference | Justified only if relational inference/explanation materially benefits the selected domain |

## Differentiation test

Use the same real policy fixtures in (a) straightforward host-language code, (b) a constrained expression/table alternative, and (c) Prolog. Compare correctness, change effort, explanation quality, runtime cost, operational complexity, and ease of debugging. If ordinary code or a simpler evaluator is clearer and cheaper, do not introduce Prolog merely to demonstrate logic programming.

## Feasibility spike

1. Collect 10–20 representative, anonymized policy cases including missing and contradictory facts.
2. Define outcome semantics: true, false, unknown, conflict, and error.
3. Implement a minimal allowlisted predicate and typed DTO mapper.
4. Prove untrusted input is never concatenated into executable Prolog source.
5. Enforce wall-clock and inference limits; test cancellation and isolation.
6. Verify stable rule-ID explanation and no unintended fact disclosure.
7. Test a clean install of the selected Prolog runtime and host binding on target platforms.

## Metrics and acceptance hypotheses

- Every fixture maps to the agreed expected semantic outcome.
- Unknown/conflict/runtime failure are never silently converted to false.
- Explanation identifies stable rule IDs and is sufficient for the selected reviewer to trace a decision.
- Resource exhaustion terminates within an agreed bound.
- Policy changes can be reviewed and versioned without unrelated application code changes.

Numerical latency and authoring-time thresholds remain open until real policy volume and update frequency are known.

## Risks and constraints

Negation and closed-world assumptions can change business meaning. Prolog term construction, query execution, and runtime bindings form security and availability boundaries. Explanations may disclose sensitive facts. Rule bundle approval, provenance, version pinning, and resource isolation must be explicit.

## Open decisions

- What actual application/policy domain is the first consumer?
- Who authors, reviews, approves, and versions rules?
- Open-world versus closed-world semantics; negation policy.
- Conflict resolution: reject, explicit priority, or multi-result?
- Prolog implementation and host binding; is Python actually the required host?
- What explanation detail can safely be exposed?
- Is hot reload needed, or is immutable process-start loading sufficient?

## G0 outcome

**Pending.** Do not select Prolog until a real policy fixture set shows a material benefit over host code and a simpler expression/decision-table engine.
