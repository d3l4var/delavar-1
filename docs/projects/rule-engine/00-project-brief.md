# Business Rule Engine — Project Brief

- Status: Proposed
- Paradigms: Logic programming with object-oriented host integration
- Candidate technology: Prolog core with Python adapter; Java/JPL is an alternative, not a parallel requirement

## Rationale and problem
Business policies often become scattered conditional logic. Explicit facts and rules can make decisions auditable, testable, and explainable.

## Purpose and goals
Evaluate versioned business rules through a narrow host-language interface and return structured outcomes with explanation traces.

## Initial capabilities
Rule bundle loading; typed fact mapping; named decision queries; matched-rule explanations; scenario fixtures; explicit ambiguity and error outcomes.

## Scope boundaries
The first release is intentionally narrow. It is not a general-purpose platform and will not add distributed deployment, persistent storage, plugins, or extra languages unless a validated use case requires them.

## Success measures
Same request and rule version produce stable outcomes under documented semantics; errors never masquerade as negative business decisions; explanations identify matched rule IDs.

## Risks and open questions
Conflict precedence and missing facts are ambiguous unless specified; unsafe term construction; query resource exhaustion; runtime binding compatibility.

## Acceptance outcomes
- [ ] Problem and primary user scenario validated.
- [ ] Scope and non-goals reviewed.
- [ ] Success measures are observable.
- [ ] Open technical decisions have owners or decision triggers.
