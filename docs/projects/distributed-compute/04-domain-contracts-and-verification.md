# Distributed Compute Lab — Domain Contracts and Verification

- Status: Proposed technical specification
- Related: 00-project-brief.md through 03-operations-runbook.md
- Initial scope is single-node actor concurrency; network distribution is deferred.

## Domain model

| Concept | Responsibility | Invariant |
|---|---|---|
| OperationRequest | One requested computation | Validated operation and bounded operands |
| WorkItem | Internal scheduled unit | Unique work ID and explicit lifecycle |
| Worker | Executes one bounded unit | No unbounded external input ownership |
| Supervisor | Monitors worker lifecycle | Restart policy is explicit and bounded |
| Result | Terminal outcome | Correlates to original request |
| LoadProfile | Reproducible workload | Records concurrency, duration, input distribution |

## Request/result contract
Define a language-neutral request with request ID, operation name, validated operands, and optional deadline. Result includes the same correlation ID, outcome class, and either a value or normalized error. Numeric domain, overflow, precision, and division-by-zero behavior must be fixed before benchmarking.

## Concurrency and delivery semantics
Bound worker count and admission/queue capacity. Define overload behavior (reject, shed, or bounded wait); never silently accumulate unbounded work. State whether requests are volatile and may be lost on restart; the initial lab does not imply durable messaging. Distinguish caller timeout from worker cancellation. Define in-flight behavior during worker crash, supervisor restart, and graceful shutdown. Bound restart intensity to avoid loops. Do not claim exactly-once execution; if retry is explored, duplicate execution must be observable and safe.

## Failure taxonomy
Validation failure, overload rejection, deadline exceeded, worker failure, supervisor restart exhaustion, shutdown cancellation, and internal runtime failure must have distinct outcomes.

## Verification matrix

| Area | Required evidence |
|---|---|
| Correctness | Property tests for operation semantics and numeric boundaries |
| Correlation | Concurrent requests never receive another request's result |
| Capacity | Queue and worker bounds hold under sustained overload |
| Supervision | Worker crash, restart, restart intensity exhaustion |
| Lifecycle | Graceful shutdown and in-flight request behavior |
| Timing | Deadline and cancellation behavior under contention |
| Benchmark | Warm-up, repetitions, workload distribution, p50/p95/p99, throughput and resource use |
| Comparison | Go comparison uses equivalent workload, semantics, machine, and method |

## Benchmark protocol
Publish runtime/compiler versions, machine/OS, CPU/memory, scheduler settings, workload generator, request mix, concurrency, duration, warm-up, repetitions, and raw results. Separate throughput, latency, recovery time, and resource cost. Do not compare unlike semantics or report only best-case throughput.

## Open decisions
Workload and numeric semantics; queue/admission and overload policy; restart policy and maximum intensity; whether HTTP adds value beyond a CLI harness; benchmark thresholds established from baseline evidence.
