# Embedded Real-Time Controller — Project Brief

- Status: Proposed
- Paradigms: Imperative and concurrent/real-time programming
- Candidate technology: C or Rust; target, HAL, and RTOS selected during discovery

## Rationale and purpose
Explore deterministic execution under hardware, memory, and timing constraints through a sensor-to-actuator controller. The project makes scheduling, interrupt handling, bounded communication, and safe failure behavior concrete.

## Goals and capabilities
Select a concrete target; read a sensor and control an output; separate interrupt work from task processing; use bounded queues; demonstrate safe behavior on sensor failure, overload, and task fault. Temperature sampling and fan control are candidate first scenarios.

## Scope and non-goals
The first release targets one selected board or emulator. It is not a safety-certified controller or a production medical/automotive control system. Remote firmware update and multi-board support are out of scope initially.

## Success measures
Reproducible firmware build; measured timing and memory budgets; tested sensor-failure and overload behavior; documented hardware/emulator procedure; safe output transitions supported by defined invariants.

## Risks and open questions
Select board, toolchain, RTOS/emulator; define worst-case response time and jitter; specify safe output and watchdog policy. Hardware-dependent claims require recorded test setup and evidence.
