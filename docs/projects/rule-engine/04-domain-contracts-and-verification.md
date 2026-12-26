# Business Rule Engine — Domain Contracts and Verification

- Status: Proposed technical specification
- Related: 00-project-brief.md through 03-operations-runbook.md
- Prolog implementation and host binding are candidates; compatibility must be proven by a spike.

## Domain model

| Concept | Responsibility | Invariant |
|---|---|---|
| RuleBundle | Immutable, versioned rule set | Bundle identity/version are explicit |
| Rule | Named decision clause | Stable rule ID and documented meaning |
| Fact | Typed input assertion | Type and provenance are validated |
| Query | Allowlisted decision request | Maps to declared predicate and bounded arguments |
| Evaluation | One evaluation under one bundle | Records bundle version and semantic outcome |
| Explanation | Trace of relevant evaluation | Stable rule IDs, not runtime internals |

## Decision semantics to define before implementation
The engine must distinguish:
- true: the decision predicate is proven;
- false: disproven under the documented closed/open-world policy;
- unknown: facts are insufficient to establish either outcome;
- conflict: incompatible applicable rules or facts are detected under the chosen policy;
- error: evaluation could not be completed safely.

Do not collapse unknown, conflict, or error into false. Truth model, negation semantics, conflict precedence, and missing-fact policy are G2 decisions and require an ADR before becoming public behavior.

## Host boundary
The host adapter accepts validated typed DTOs and maps them to a restricted term representation. It must not concatenate user text into executable Prolog source. Only named allowlisted predicates may be called. Runtime terms, engine handles, and binding-specific exceptions must not escape the adapter. Responses identify bundle version, decision outcome, stable explanation references, and normalized error category where applicable.

## Evaluation lifecycle and limits
Define per-evaluation wall-clock, inference/step, fact-count, term-depth, and memory limits. Define request isolation, cancellation, and whether state can leak between evaluations. Prefer immutable reviewed bundles and no mutable global facts in the initial release.

## Error taxonomy
Input (invalid fact/type/term/query); policy (predicate not allowlisted or bundle not approved); semantic (unknown/conflict under declared semantics); limit (time/inference/memory budget exhausted); runtime (Prolog or binding failure); internal (unexpected adapter failure). Semantic outcomes are not infrastructure errors.

## Verification matrix

| Area | Required evidence |
|---|---|
| Semantics | Truth table for true/false/unknown/conflict/error |
| Rules | Deterministic fixtures for each rule and rule interaction |
| Mapping | Type, Unicode, nesting, malformed and adversarial term tests |
| Isolation | Repeated evaluations show no cross-request fact leakage |
| Limits | Timeout, inference cap, memory and input bounds |
| Explanations | Stable rule IDs; no unintended sensitive-fact disclosure |
| Compatibility | Clean runtime/binding install and declared platform matrix |
| Regression | Versioned golden scenarios for every approved rule bundle |

## Release evidence
Record Prolog implementation/version, host runtime, binding version, OS, bundle hash, test commit, semantic policy version, and reproducible results.

## Open decisions
Prolog implementation and Python binding; open/closed-world and negation assumptions; conflict policy; explanation privacy; runtime isolation and enforceable limits.
