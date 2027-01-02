# Roadmap — `supervisor`

## Current State (`0.3.4`)

- Pure-Lin OTP-style supervisor (`OneForOne` / `OneForAll`, `resilience.RetryPolicy` backoff, sliding-window `RestartTracker`, `Mutex[SupervisorState]`, LIFO graceful shutdown, `0 unsafe`) verified on **Lin 0.22.0**.
- Real `Lin 0.22.0` baselines (`--opt speed`): `BenchBackoffCompute` `9.7 ns` (`0 B/0`), `BenchRestartDecision` `29.9 ns` (`0 B/0`), `BenchStatusSnapshot` `353.2 ns` (`304 B/2`), `BenchChildRegister100` `34.1 us`.

## Staged Evolution

### Stage 1 — OTP Strategy Parity (`0.3.x` -> `0.4.0`)
- Add `RestartStrategy.RestForOne` (restarts only the failing child and children registered after it in dependency order).
- Support nested child supervisors (`Supervisor` adaptable as a `ChildSpec` with propagated `Stop()`).
- Add per-child `shutdownTimeoutMs` budget and optional panic-capture (`recover`) restart mode for misbehaving `runFn` closures.

### Stage 2 — Stress & Dynamic Membership (`0.4.x`)
- Support dynamic `StartChild` / `TerminateChild` on a running supervisor without restarting siblings.
- Standalone `>= 60s` concurrent multi-child flap/trip/LIFO-stop stress harness under `--opt speed` and `--race`.

### Stage 3 — Pre-1.0 Stabilization (`1.0.0`)
- Freeze `Supervisor`, `ChildSpec`, `RestartStrategy`, `RestartTracker`, and `SupervisorErrorKind` contracts (`semver-check 0 breaking`).

## Upstream Prerequisites

- `lin-community/resilience` (`>=0.1.5`): deterministic `RetryPolicy` exponential backoff.

## Exit Criteria (S / A / B / C)

| Grade | Exit Criteria |
| --- | --- |
| **C** | `OneForOne` restart loop and `Stop()` compile and pass basic tests. |
| **B** | `OneForAll` LIFO shutdown, `RestartTracker` sliding-window tripping, `healthFn`/`stopFn`, and `LifecycleLogger` pass under `--race`. |
| **A (Current)** | Zero warnings on Lin 0.22.0 (`fmt`/`check --include-tests`/`test` def + `--opt speed` + `--race`), `semver-check 0 breaking`, `0 unsafe`, zero-alloc backoff/tracker hot paths, real `0.22.0` benchmarks, bilingual README + Tier 2 docs. |
| **S** | `RestForOne` + panic-recovery child isolation + `>= 60s` concurrent flap/trip/LIFO-shutdown stress harness (`0` goroutine leaks, `0` unexpected errors). |
