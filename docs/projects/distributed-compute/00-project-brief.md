# Distributed Compute Lab — Project Brief

- Status: Proposed
- Paradigms: Concurrent and functional programming
- Candidate technology: Elixir/Erlang OTP; bounded Go comparison if useful

## Rationale and problem
The calculator is a compact workload for studying actor isolation, message passing, supervision, overload, and recovery. The reusable output is a worker/supervision pattern, not arithmetic.

## Purpose and goals
Process concurrent operation requests through bounded supervised workers with explicit timeout, overload, and failure semantics.

## Initial capabilities
Validated operation messages; dispatcher; bounded worker pool; supervision/restart; correlation IDs; load and fault-injection harness; graceful shutdown.

## Scope boundaries
The first release is intentionally narrow. It is not a general-purpose platform and will not add distributed deployment, persistent storage, plugins, or extra languages unless a validated use case requires them.

## Success measures
Correct results under concurrent load and controlled worker failure; bounded overload; measured limits and documented delivery guarantees.

## Risks and open questions
Unbounded mailboxes; duplicate/replayed work; ambiguous in-flight loss; restart loops; misleading performance comparisons.

## Acceptance outcomes
- [ ] Problem and primary user scenario validated.
- [ ] Scope and non-goals reviewed.
- [ ] Success measures are observable.
- [ ] Open technical decisions have owners or decision triggers.
