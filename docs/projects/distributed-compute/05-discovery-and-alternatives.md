# Distributed Compute Lab — Discovery and Alternatives

- Status: Proposed discovery plan
- Gate: G0 — not yet passed
- Related: 00-project-brief.md through 04-domain-contracts-and-verification.md; ../../DISCOVERY_REGISTER.md

## Problem hypothesis

Systems that process independent jobs concurrently must isolate failures, limit overload, supervise worker lifecycles, and define what happens to in-flight work during restart or shutdown.

**Hypothesis, not validated fact:** an OTP actor-based worker service can provide a useful reusable concurrency pattern for workloads where isolation and supervision matter more than raw arithmetic throughput.

## Candidate user and first scenario

Candidate users: developers building background job processors or concurrent services. Candidate workload must be a set of independent, bounded jobs with a measurable arrival rate, service-time distribution, and failure mode. The existing calculator example is a protocol exercise only; it is not sufficient evidence of practical value.

A better first scenario might be thumbnail generation, document conversion, webhook processing, or CPU-bound batch transforms, but no scenario is selected yet.

## Standalone deliverable

A single-node service/library with bounded admission, supervised workers, correlation IDs, explicit queue-full behavior, timeout/cancellation, graceful shutdown, and a load/fault-injection harness. Multi-node distribution and durable queues remain out of scope initially.

## Alternatives

| Alternative | Strength | Why build/why not |
|---|---|---|
| Async tasks in one process | Low overhead and simple deployment | Best when tasks are lightweight and failures need not be isolated |
| Thread/process pool | Familiar bounded parallelism | Strong baseline for CPU-bound or blocking work |
| Go goroutines/channels | Simple concurrency model and broad ecosystem | Useful comparison; avoid turning this into an unbounded language bake-off |
| Elixir/Erlang OTP | Actor isolation, supervision, fault-oriented runtime | Justified if supervision/recovery behavior is the central learning and product requirement |
| Existing queue/worker system | Durable delivery, retries, monitoring, ecosystem | Prefer for production needs that exceed the lab's bounded scope |

## Differentiation test

Run identical workload and fault scenarios through a minimal process-pool baseline and the OTP implementation. Compare correctness, tail latency, throughput, memory, overload behavior, worker recovery, and shutdown. Do not claim a framework is faster from a toy arithmetic benchmark.

## Feasibility spike

1. Select one representative job type and realistic input-size distribution.
2. Specify admission capacity, queue capacity, worker count, timeout, and shutdown deadline.
3. Inject worker crashes, slow jobs, duplicate submissions, caller cancellation, and overload.
4. Record what happens to queued, running, completed, and ambiguous in-flight jobs.
5. Verify bounded memory and explicit rejection/backpressure.
6. Measure p50/p95/p99 latency, throughput, memory, recovery time, and error rate.
7. Compare with a bounded process-pool baseline on the same host and workload.

## Metrics and acceptance hypotheses

- No unbounded queue growth under overload.
- Every accepted job reaches a documented terminal/ambiguous state.
- Worker failure does not corrupt unrelated jobs.
- Recovery and shutdown complete within defined budgets.
- Delivery guarantees (at-most-once/at-least-once/best-effort) are explicit and tested.
- Performance comparisons include equivalent work and full end-to-end costs.

Numerical service-level thresholds remain open until the workload is selected.

## Risks and constraints

Actor mailboxes can still become unbounded if admission is not controlled. Supervision can create restart loops. In-memory work is not durable; a process crash can lose queued or in-flight work. Do not imply exactly-once processing. Retries require idempotent handlers or deduplication semantics.

## Open decisions

- Which actual workload is representative?
- Is the goal CPU-bound, I/O-bound, or mixed work?
- What are the acceptable queueing and tail-latency budgets?
- What delivery semantics does the consumer need?
- Is Elixir/OTP the target or should Erlang be used directly?
- Is a Go comparison useful for this workload, and what single baseline is sufficient?
- Does the lab need an HTTP API, or is a CLI/load harness enough?

## G0 outcome

**Pending.** Keep single-node scope. Accept only after a real workload and failure model are selected and bounded-overload behavior is demonstrated.
