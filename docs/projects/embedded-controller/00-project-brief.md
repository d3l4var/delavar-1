# Embedded Real-Time Controller — Project Brief

- Status: Proposed
- Candidate technology: C or Rust; target, HAL, and RTOS selected during discovery

## Rationale and purpose
Explore deterministic execution under hardware, memory, and timing constraints through a sensor-to-actuator controller.

## Goals and capabilities
Represent validated subject-predicate-object triples; provide immutable graph transformations; support pattern queries and bounded traversal; preserve provenance.

## Scope and non-goals
The first release is intentionally narrow. It is not a general-purpose platform. Additional languages, persistence, distributed deployment, and extensibility require a validated use case.

## Success measures
Reproducible firmware build; measured timing and memory budgets; tested sensor-failure and overload behavior; documented hardware/emulator procedure.

## Risks and open questions
Select board, toolchain, RTOS/emulator; define worst-case response time and jitter; specify safe output and watchdog policy.
