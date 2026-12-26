# Embedded Real-Time Controller — Discovery and Alternatives

- Status: Proposed discovery plan
- Gate: G0 — not yet passed
- Related: 00-project-brief.md through 04-domain-contracts-and-verification.md; ../../DISCOVERY_REGISTER.md

## Problem hypothesis

A microcontroller application must meet timing and memory constraints while interacting with sensors and actuators. Interrupt handling, scheduling, bounded communication, and fault-state behavior are observable engineering concerns.

**Hypothesis, not validated fact:** a narrowly scoped sensor-to-actuator demonstrator can provide a useful reusable real-time control pattern and evidence about C/Rust, RTOS, and hardware trade-offs.

## Candidate user and first scenario

Candidate user: an embedded developer or learner with access to a specific board and basic measurement equipment. Temperature sampling with fan control is one candidate scenario only. The first scenario must be selected based on accessible hardware, sensor/actuator availability, and a clearly safe output state.

## Standalone deliverable

Firmware for one declared board (or a host emulator plus later hardware target) that samples one sensor, runs a deterministic control state machine, drives one output, uses bounded queues, and records timing/fault behavior. It is not a safety-certified controller.

## Alternatives

| Alternative | Strength | Why build/why not |
|---|---|---|
| Host simulation only | Cheap, deterministic unit testing | Useful for control logic but cannot prove hardware timing or electrical behavior |
| Arduino-style framework | Fast bring-up and broad board support | Prefer for simple prototypes; may hide scheduling/interrupt details |
| Bare-metal C | Direct hardware control, mature ecosystem | Strong baseline for low-level learning and broad support |
| Rust embedded ecosystem | Memory-safety benefits and typed peripheral abstractions | Attractive if board/HAL support is mature enough for the selected target |
| RTOS (e.g. FreeRTOS/Zephyr) | Scheduling, synchronization, drivers, ecosystem | Use only if the scenario needs concurrent tasks and target support is verified |

## Differentiation test

Compare the smallest viable implementation approach on the same board and scenario. Evaluate reproducible build/flash, peripheral support, memory footprint, timing instrumentation, interrupt/task behavior, fault response, and debugging quality. Do not select an RTOS or language before confirming board support.

## Feasibility spike

1. Select board revision, toolchain, debug probe, sensor, actuator/output, power arrangement, and host OS.
2. Build and flash a minimal program; record firmware hash and recovery procedure.
3. Read the selected sensor and toggle a safe output.
4. Implement a host-testable deterministic control state machine.
5. Instrument task period, response time, jitter, stack watermark, RAM/flash use, and queue occupancy.
6. Inject invalid/stale sensor values, queue overflow, task stall, and peripheral failure.
7. Verify safe output transition and watchdog recovery on actual hardware where applicable.

## Metrics and acceptance hypotheses

- Firmware build and flash are reproducible for a declared board revision.
- Control state transitions pass host unit/property tests.
- Timing measurements are collected with a documented method and uncertainty.
- Stack, RAM, flash, queue, and task budgets are recorded.
- Each injected fault reaches a documented output state.
- Emulator evidence and hardware evidence are clearly distinguished.

Numerical timing budgets cannot be set until the board, sensor, actuator, and control scenario are selected.

## Risks and constraints

Incorrect output behavior can damage hardware or create hazards. Use low-energy, non-hazardous demonstrations and a documented safe state. Watchdog reset is not proof of safe actuator state. Toolchain/HAL maturity, board revision, electrical limits, and measurement equipment constrain feasibility. No safety-critical deployment is in scope.

## Open decisions

- Which board and revision are available?
- Which sensor/actuator pair can be tested safely?
- What response-time, jitter, memory, and power budgets apply?
- C or Rust based on actual HAL/driver support?
- Bare metal or RTOS based on concurrency needs?
- Which debug probe and timing instrumentation are available?
- Is hardware-in-loop testing feasible, or is the first milestone explicitly emulator-only?

## G0 outcome

**Pending and intentionally deferred.** Do not begin firmware implementation until board, peripherals, safe-state definition, and reproducible test setup are identified.
