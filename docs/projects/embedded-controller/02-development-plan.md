# Embedded Real-Time Controller — Development Plan

- Status: Proposed

## Milestones
1. **M1 — Select board/emulator and toolchain.** Deliver implementation, tests, documentation, and evidence.
2. **M2 — Define timing, memory, and safe-state requirements.** Deliver implementation, tests, documentation, and evidence.
3. **M3 — Host-testable control state machine.** Deliver implementation, tests, documentation, and evidence.
4. **M4 — HAL and sensor/actuator bring-up.** Deliver implementation, tests, documentation, and evidence.
5. **M5 — Scheduling, queue, watchdog, fault handling.** Deliver implementation, tests, documentation, and evidence.
6. **M6 — Timing/resource verification and firmware release.** Deliver implementation, tests, documentation, and evidence.

## Test strategy
Host unit/property tests; fake HAL tests; emulator scheduling tests; fault injection for sensor loss and queue overflow; hardware-in-loop timing measurements.

## Quality gates
- [ ] Correctness and invalid-input cases pass.
- [ ] Resource and failure boundaries are tested.
- [ ] Build/test commands are verified on declared platforms.
- [ ] Performance or timing claims have reproducible evidence.
- [ ] Documentation matches implemented behavior.

## Definition of done
A milestone is complete only when code, tests, documentation, and verification evidence are committed. A reusable release also requires a versioned interface, examples, compatibility policy, and release notes.
