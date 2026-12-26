# Embedded Real-Time Controller — Domain Contracts and Verification

- Status: Proposed technical specification
- Related: 00-project-brief.md through 03-operations-runbook.md
- Board, HAL, toolchain, and RTOS remain undecided pending discovery.

## Domain model

| Concept | Responsibility | Invariant |
|---|---|---|
| SensorSample | One acquired measurement | Units, range, timestamp and validity are explicit |
| ControlCommand | Requested actuator state | Range and safe-state constraints are enforced |
| ControlState | Host-testable controller state | Transitions are deterministic for the same input sequence |
| Queue | Transfers data between contexts | Capacity and overflow behavior are bounded |
| SafetySupervisor | Enforces safe behavior | Fault transitions have defined output state |
| Watchdog | Detects stalled execution | Timeout and recovery policy match target capabilities |

## Timing contract
After selecting a target, define task periods, deadlines, worst-case response-time budget, jitter tolerance, interrupt latency assumptions, stack and memory limits, and clock source. Distinguish measured timing from analytically bounded worst-case timing. A test on an emulator is not hardware timing evidence.

## Sensor-to-actuator behavior
Define units, conversion, valid ranges, stale-sample policy, sensor-disconnect behavior, actuator limits, startup state, shutdown state, and fault-state output. Define hysteresis/debounce only if the chosen control scenario needs it. Temperature/fan behavior remains an example until accepted as the first scenario.

## Concurrency and interrupt rules
Interrupt handlers perform bounded minimal work and do not block. Transfer data through bounded queues or atomics with documented memory ordering. Define queue-full behavior; never overwrite critical data silently. Avoid dynamic allocation in time-critical paths unless bounded and justified. Shared state must have explicit ownership and synchronization.

## Safety boundary
This is a learning controller, not a safety-certified product. Define a safe output state for each detected fault and verify the transition. A watchdog reset alone is not proof of safe actuator behavior. Flashing and recovery procedures must identify the exact board revision and image.

## Failure taxonomy
Invalid sensor value, stale/missing sensor, queue overflow, missed deadline, task stall, watchdog event, actuator/HAL failure, and internal fault are distinct diagnosable events.

## Verification matrix

| Area | Required evidence |
|---|---|
| State machine | Host unit/property tests for all transitions and boundary values |
| HAL | Fake driver tests and hardware bring-up evidence |
| Queue | Capacity, overflow, producer/consumer concurrency tests |
| Timing | Period/deadline/jitter measurements on declared target |
| Fault handling | Sensor loss, invalid reading, task stall, actuator failure |
| Memory | Static allocation/map review, stack watermark and RAM/flash budget |
| Watchdog | Deliberate stall and verified recovery/output behavior |
| Reproducibility | Board revision, toolchain, linker config, firmware hash and flashing steps |

## Hardware-in-loop protocol
Record board revision, peripherals, sensor/actuator models, power conditions, probe/instrument, firmware hash, test duration, sampling method, and raw measurements. Repeat under expected load and injected faults. Report measurement uncertainty and distinguish observed maxima from proven worst-case bounds.

## Open decisions
Target board/emulator; C versus Rust; HAL and RTOS; timing/safety budgets; sensor/actuator scenario; watchdog behavior; hardware test equipment and reproducibility procedure.
