# Knowledge Graph Engine — Project Brief

- Status: Proposed
- Paradigms: Functional, logic-oriented querying, and scripting
- Candidate technology: Clojure core; Python ingestion through a language-neutral interface

## Rationale and problem
Multi-hop relationships can be obscured in nested or relational records. An immutable graph core enables explicit facts, reproducible transformations, and explainable traversal.

## Purpose and goals
Provide validated triple representation, deterministic query primitives, bounded traversal, and provenance-aware results.

## Initial capabilities
Triple validation; immutable graph values; pattern matching; filtering/joins; bounded traversal; JSON/CSV import-export; CLI queries; provenance.

## Scope boundaries
The first release is intentionally narrow. It is not a general-purpose platform and will not add distributed deployment, persistent storage, plugins, or extra languages unless a validated use case requires them.

## Success measures
Import sample data, run documented queries, inspect provenance, and reproduce results with bounded execution.

## Risks and open questions
Identity and literal normalization; duplicate versus conflicting assertions; unbounded traversal; premature language bridge or database choice.

## Acceptance outcomes
- [ ] Problem and primary user scenario validated.
- [ ] Scope and non-goals reviewed.
- [ ] Success measures are observable.
- [ ] Open technical decisions have owners or decision triggers.
