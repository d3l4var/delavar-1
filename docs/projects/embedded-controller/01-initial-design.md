# Embedded Real-Time Controller — Initial Design

- Status: Proposed

## System boundary and architecture
HAL/drivers provide sensor, actuator, clock, and watchdog access. A bounded acquisition-to-control queue feeds a host-testable control task and safety supervisor. Interrupt handlers remain short.

## Contracts and state
Define input/output types, validation, error categories, ownership, and versioning before exposing the interface. Document state lifetime and recovery behavior. Do not leak implementation-specific types across boundaries.

## Security and failure behavior
Validate untrusted input and bound resource use. Specify malformed input, timeout, cancellation, overload, and partial-failure behavior. Use least privilege and avoid logging sensitive payloads.

## Trade-offs
Define task periods, priorities, deadlines, jitter, stack, and queue limits after target selection. Avoid dynamic allocation in time-critical paths unless bounded and justified.

## Deferred decisions
Platform matrix, persistence, deployment topology, and optional language bridges remain open until discovery and compatibility tests.
