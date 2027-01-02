# supervisor

English | [简体中文](README.zh-CN.md)

Pure-Lin OTP-style coroutine and task supervisor with `OneForOne` / `OneForAll` restart strategies, exponential backoff powered by [`resilience`](https://github.com/lin-community/resilience) (`RetryPolicy`), sliding-window restart-intensity tripping, optional health probe and shutdown callbacks, an optional lock-free `LifecycleLogger` callback (`(LogLevel, String, String, I64) -> Unit`, removing the former `grove` dependency in `0.3.0`), and strict LIFO reverse graceful shutdown.

Built for [Lin](https://github.com/linlang-dev/lin) `>=0.22.0`.

## Installation

```toml
[dependencies]
"lin-community/supervisor" = "0.3.4"
```

## Features

- **Exact-Name OTP-Style API**: `RestartStrategy` (`OneForOne`, `OneForAll`), `ChildState` (`Pending`, `Running`, `Restarting`, `Stopped`, `Tripped`), `ChildSpec`, `ChildStatus`, `SupervisorStatus`, and `Supervisor`.
- **Restart Strategies**:
  - `OneForOne`: restarts only the failing child after exponential backoff.
  - `OneForAll`: stops all children in strict LIFO reverse order and restarts every child in FIFO order.
- **Exponential Backoff**: delegates delay calculation directly to `resilience.RetryPolicy` with overflow-safe clamping (`ComputeBackoffMs`).
- **Restart-Intensity Tripping**: sliding-window `RestartTracker` (`maxRestarts` within `windowMs`) backed by a lazily allocated circular ring buffer with zero steady-state heap allocations and monotonic clock-rollback clamping. Exceeding `maxRestarts` transitions the failing child to `.Tripped`.
- **LIFO Graceful Shutdown**: `Stop()` wakes the controller immediately via a `Channel[Unit]` stop signal, stops children in reverse registration order (`n - 1` down to `0`), executes optional `stopFn` hooks once per child outside locks, and exits cleanly well under `500ms`.
- **Concurrency & Callback Safety**: `Supervisor` stores a shared `Mutex[SupervisorState]` handle (C4/C7) with SoA status snapshots and hybrid O(1) duplicate-name indexing. All user callbacks (`runFn`, `healthFn`, `stopFn`) and optional `LifecycleLogger` emissions run outside the lock (P8).
- **Pre-Alloc Limits**: `SupervisorLimits{ maxChildren: 4096 }` validates capacity before registering children (P3).

## Quick Start

```lin
import supervisor

let sup = supervisor.Supervisor.New(.OneForOne)
_ = sup.AddChild(supervisor.ChildSpec{
	name: "worker"
	runFn: () => true
	maxRestarts: 5
	windowMs: 60000
	baseBackoffMs: 50
	maxBackoffMs: 5000
})
match sup.Start() {
	.Ok(_) => {}
	.Err(e) => panic e.ToString()
}
let status = sup.Status()
let _ = status.running
sup.Stop()
```

### Optional Health Probe, Shutdown Hook, and Logging

```lin
import supervisor

let sup = supervisor.Supervisor.New(.OneForAll).WithLogger((level, msg, child, restarts) => {
	let _ = (level.ToString(), msg, child, restarts)
})
_ = sup.AddChild(supervisor.ChildSpec{
	name: "db"
	runFn: () => true
	healthFn: .Some(() => true)
	stopFn: .Some(() => {})
})
_ = sup.Start()
let healthy = sup.RunHealthChecks()
let _ = healthy
sup.Stop()
```

## API Reference

- `RestartStrategy`: `OneForOne` | `OneForAll` (implements `ToString`)
- `ChildState`: `Pending` | `Running` | `Restarting` | `Stopped` | `Tripped` (implements `ToString`)
- `SupervisorErrorKind`: `InvalidConfig` | `DuplicateChild` | `LimitExceeded` | `AlreadyRunning` (implements `Eq`, `ToString`)
- `SupervisorError`: `{ pub kind: SupervisorErrorKind; pub message: String }` (`New(kind, message)`, implements `Eq`, `ToString`)
- `SupervisorLimits`: `{ pub maxChildren: I64 = 4096 }` (`Default()`, `Validate() -> Unit ! SupervisorError`)
- `ChildSpec`: `{ pub name: String; pub runFn: () -> Bool; pub maxRestarts: I64 = 5; pub windowMs: I64 = 60000; pub baseBackoffMs: I64 = 50; pub maxBackoffMs: I64 = 5000; pub healthFn: ?(() -> Bool) = .None; pub stopFn: ?(() -> Unit) = .None }`
- `ChildStatus`: `{ pub name: String; pub state: ChildState; pub restarts: I64 }`
- `SupervisorStatus`: `{ pub running: Bool; pub children: List[ChildStatus] }`
- `RestartDecision`: `{ pub shouldRestart: Bool; pub tripped: Bool; pub backoffMs: I64; pub restartsInWindow: I64 }`
- `ComputeBackoffMs(baseBackoffMs: I64, maxBackoffMs: I64, attempt: I64) -> I64`
- `RestartTracker`: `New(maxRestarts, windowMs, baseBackoffMs, maxBackoffMs)`, `Reset()`, `ActiveCountAt(nowMs)`, `RecordFailureAt(nowMs)`
- `LogLevel`: `Trace` | `Debug` | `Info` | `Warn` | `Error` (implements `ToString`)
- `LifecycleLogger`: `(LogLevel, String, String, I64) -> Unit`
- `Supervisor`:
  - `New(strategy: RestartStrategy) -> Supervisor`
  - `NewWithLimits(strategy: RestartStrategy, limits: SupervisorLimits) -> Supervisor ! SupervisorError`
  - `WithLogger(self, logger: LifecycleLogger) -> Supervisor`
  - `Strategy(self) -> RestartStrategy`
  - `ChildCount(self) -> I64`
  - `AddChild(self, spec: ChildSpec) -> Unit ! SupervisorError`
  - `Start(self) -> Unit ! SupervisorError`
  - `Stop(self)` (idempotent, LIFO reverse shutdown `<500ms`)
  - `RunHealthChecks(self) -> Bool`
  - `Status(self) -> SupervisorStatus`

## Performance Baselines

Measured with `lin bench --opt speed --time 100ms --samples 3 .` on Apple Silicon (`aarch64-macos`, Lin `0.22.0`):

| Benchmark | `0.3.1` Baseline | `0.3.4` Optimized | Speedup | B/op | Allocs/op |
| --- | --- | --- | --- | --- | --- |
| `BenchBackoffCompute` | `25.3 ns` | `9.7 ns` | `2.61x` | `0 B` | `0` |
| `BenchRestartDecision` | `80.1 ns` (`39 B`) | `29.9 ns` | `2.68x` | `0 B` | `0` |
| `BenchChildRegister100` | `76.1 us` (`110a`) | `34.1 us` | `2.23x` | `53.8 KB` | `27` |
| `BenchStatusSnapshot` | `446.0 ns` | `353.2 ns` | `1.26x` | `304 B` | `2` |

## Known Limitations

- Child `runFn` callbacks are cooperative: returning `false` triggers restart evaluation, and returning `true` runs the optional `healthFn` (if configured) before marking the child cleanly stopped. A child coroutine that blocks indefinitely without cooperating cannot be forcibly preempted by Lin.
- `OneForAll` marks the triggering child as `.Tripped` and stops sibling children as `.Stopped` when restart intensity is exceeded; `.Tripped` status is preserved post-`Stop()` until the next `Start()`.
- Controller polling uses short sleep slices (`2ms` idle poll, `5ms` backoff slice) for predictable cross-platform wakeups on Linux and Windows.
- `RestForOne` and nested multi-level supervisor trees are not included in `0.3.0`.

## License

Apache-2.0 — see [LICENSE](LICENSE).
