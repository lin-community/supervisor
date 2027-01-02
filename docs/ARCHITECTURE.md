# Architecture — `supervisor` (`0.3.4`)

## 1. Role & DAG Layering

`supervisor` is a **Tier 2** pure-Lin Erlang/OTP-style coroutine and task supervisor library for the Lin programming language (`>=0.22.0`).

- **Purity**: 100% `[pure]` Lin — zero `unsafe`, zero FFI, decoupled from `grove` since `0.3.0` via an optional lock-free `LifecycleLogger` callback.
- **Direct Dependencies**:
  - `lin-community/resilience` (`>=0.1.5`): `RetryPolicy` exponential backoff calculation (`ComputeBackoffMs`).
- **Downstream Consumers**: `edge`, `bastion`, `service`, `arbor`, and long-running background worker daemons.

## 2. Module Map & Child Lifecycle State Machine

| Module | Responsibility |
| --- | --- |
| `src/errors.lin` | `SupervisorErrorKind` (`InvalidConfig`, `DuplicateChild`, `LimitExceeded`, `AlreadyRunning`) & `SupervisorError` |
| `src/types.lin` | `RestartStrategy` (`OneForOne`, `OneForAll`), `ChildState`, `SupervisorLimits` (`DEFAULT_MAX_CHILDREN = 4096`), `ChildSpec`, `ChildStatus`, `SupervisorStatus`, `RestartDecision`, `LogLevel`, `LifecycleLogger` |
| `src/policy.lin` | `MonotonicNowMs`, overflow-safe `ComputeBackoffMs` (backed by `resilience.RetryPolicy`), zero-steady-state-alloc sliding-window `RestartTracker` ring buffer |
| `src/supervisor.lin` | `Supervisor` controller (`Mutex[SupervisorState]`, hybrid O(1) duplicate-name index, SoA status snapshots, `Channel[Unit]` stop signal, LIFO reverse shutdown, lock-free callbacks) |

```text
                Start()
  Pending ──────────────────▶ Running ──(runFn returns true + healthFn ok)──▶ Stopped
     ▲                           │
     │ backoff <= maxRestarts    │ runFn returns false / healthFn fails
     │                           ▼
  Restarting ◀──── RestartTracker.RecordFailureAt(nowMs)
                                 │
                                 │ restartsInWindow > maxRestarts
                                 ▼
                              Tripped  (OneForAll stops siblings in LIFO order)
```

## 3. Concurrency, Backpressure & Failure Degradation

- **Lock-Free User Callbacks (P8)**: `runFn`, `healthFn`, `stopFn`, and `LifecycleLogger` always execute strictly outside `Mutex[SupervisorState]` so user code can call `Status()` or `Stop()` without deadlocking.
- **Zero-Alloc Sliding-Window Tripping**: `RestartTracker` tracks failure timestamps in a lazily allocated circular ring buffer with monotonic clock-rollback clamping (`0 B/op`, `0 allocs/op` at `29.9 ns`). Exceeding `maxRestarts` within `windowMs` transitions the failing child to `.Tripped`.
- **LIFO Graceful Shutdown**: `Stop()` is idempotent, signals the controller immediately via `Channel[Unit]`, stops children in strict reverse registration order (`n - 1` down to `0`), invokes each `stopFn` at most once outside locks, and exits cleanly well under `500 ms`.
- **Pre-Alloc Bounds (P3)**: `SupervisorLimits.maxChildren` (default `4096`) rejects excessive child registration with `.LimitExceeded` before allocating slots.

## 4. Explicit Non-Goals

- No forcible preemption of non-cooperative blocking coroutines (Lin coroutines cooperate via `runFn` return values and `stopFn` cancellation hooks).
- No `RestForOne` strategy or nested hierarchical supervisor trees in `0.3.x`.
- No built-in structured logging backend or metrics exporter (inject via `WithLogger` or sample `Status()`).
