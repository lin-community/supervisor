# supervisor

[English](README.md) | 简体中文

纯 [Lin](https://github.com/linlang-dev/lin) Erlang/OTP 风格协程与子任务监督树：支持 `OneForOne` / `OneForAll` 重启策略、复用 [`resilience`](https://github.com/lin-community/resilience)（`RetryPolicy`）的指数退避、滑动窗口重启强度熔断、可选健康探针与停机回调、零外部依赖的 `LifecycleLogger` 回调接口（`(LogLevel, String, String, I64) -> Unit`，`0.3.0` 已移除对 `grove` 的依赖），以及严格的 LIFO 逆序优雅停机。

要求 Lin 工具链 `>=0.22.0`。

## 安装

```toml
[dependencies]
"lin-community/supervisor" = "0.3.4"
```

## 核心特性

- **精确公开契约**：提供 `RestartStrategy`（`OneForOne`、`OneForAll`）、`ChildState`（`Pending`、`Running`、`Restarting`、`Stopped`、`Tripped`）、`ChildSpec`、`ChildStatus`、`SupervisorStatus` 与 `Supervisor`。
- **两种重启策略**：
  - `OneForOne`：仅对失败的子任务执行指数退避与重启。
  - `OneForAll`：先按 LIFO 逆序停止全部子任务，再按 FIFO 顺序重启全部子任务。
- **指数退避**：直接复用 `resilience.RetryPolicy` 计算延迟，并对溢出与负数输入做安全钳制（`ComputeBackoffMs`）。
- **重启强度熔断**：滑动窗口 `RestartTracker`（`windowMs` 内最多允许 `maxRestarts` 次重启），采用惰性分配的环形缓冲区实现稳态零堆分配，并防御时钟回拨。超限后目标子任务转入 `.Tripped` 状态停止重启。
- **LIFO 逆序优雅停机**：`Stop()` 通过 `Channel[Unit]` 停止信号立即唤醒控制协程，按注册逆序（`n - 1` 到 `0`）逐个回收子任务并在锁外调用 `stopFn`（每个子任务至多一次），干净退出耗时 `< 500ms`。
- **并发与回调安全**：`Supervisor` 采用共享 `Mutex[SupervisorState]` 句柄（C4/C7）结合 SoA 状态快照与混合 O(1) 重名索引；所有外部回调（`runFn`、`healthFn`、`stopFn`）及 `LifecycleLogger` 日志回调全程在锁外执行（P8）。
- **分配前硬上限**：`SupervisorLimits{ maxChildren: 4096 }` 在注册子任务前校验上限（P3）。

## 快速开始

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

### 可选健康探针、停机回调与结构化日志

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

## API 概览

- `RestartStrategy`：`OneForOne` | `OneForAll`（实现 `ToString`）
- `ChildState`：`Pending` | `Running` | `Restarting` | `Stopped` | `Tripped`（实现 `ToString`）
- `SupervisorErrorKind`：`InvalidConfig` | `DuplicateChild` | `LimitExceeded` | `AlreadyRunning`（实现 `Eq`、`ToString`）
- `SupervisorError`：`{ pub kind: SupervisorErrorKind; pub message: String }`（`New(kind, message)`，实现 `Eq`、`ToString`）
- `SupervisorLimits`：`{ pub maxChildren: I64 = 4096 }`（`Default()`、`Validate() -> Unit ! SupervisorError`）
- `ChildSpec`：`{ pub name: String; pub runFn: () -> Bool; pub maxRestarts: I64 = 5; pub windowMs: I64 = 60000; pub baseBackoffMs: I64 = 50; pub maxBackoffMs: I64 = 5000; pub healthFn: ?(() -> Bool) = .None; pub stopFn: ?(() -> Unit) = .None }`
- `ChildStatus`：`{ pub name: String; pub state: ChildState; pub restarts: I64 }`
- `SupervisorStatus`：`{ pub running: Bool; pub children: List[ChildStatus] }`
- `RestartDecision`：`{ pub shouldRestart: Bool; pub tripped: Bool; pub backoffMs: I64; pub restartsInWindow: I64 }`
- `ComputeBackoffMs(baseBackoffMs: I64, maxBackoffMs: I64, attempt: I64) -> I64`
- `RestartTracker`：`New(maxRestarts, windowMs, baseBackoffMs, maxBackoffMs)`、`Reset()`、`ActiveCountAt(nowMs)`、`RecordFailureAt(nowMs)`
- `LogLevel`：`Trace` | `Debug` | `Info` | `Warn` | `Error`（实现 `ToString`）
- `LifecycleLogger`：`(LogLevel, String, String, I64) -> Unit`
- `Supervisor`：
  - `New(strategy: RestartStrategy) -> Supervisor`
  - `NewWithLimits(strategy: RestartStrategy, limits: SupervisorLimits) -> Supervisor ! SupervisorError`
  - `WithLogger(self, logger: LifecycleLogger) -> Supervisor`
  - `Strategy(self) -> RestartStrategy`
  - `ChildCount(self) -> I64`
  - `AddChild(self, spec: ChildSpec) -> Unit ! SupervisorError`
  - `Start(self) -> Unit ! SupervisorError`
  - `Stop(self)`（幂等，LIFO 逆序停机 `<500ms`）
  - `RunHealthChecks(self) -> Bool`
  - `Status(self) -> SupervisorStatus`

## 性能基准（Performance Baselines）

在 Apple Silicon（`aarch64-macos`，Lin `0.22.0`）下使用 `lin bench --opt speed --time 100ms --samples 3 .` 实测：

| 基准项 | `0.3.1` 基线 | `0.3.4` 优化后 | 加速比 | B/op | Allocs/op |
| --- | --- | --- | --- | --- | --- |
| `BenchBackoffCompute` | `25.3 ns` | `9.7 ns` | `2.61x` | `0 B` | `0` |
| `BenchRestartDecision` | `80.1 ns` (`39 B`) | `29.9 ns` | `2.68x` | `0 B` | `0` |
| `BenchChildRegister100` | `76.1 us` (`110a`) | `34.1 us` | `2.23x` | `53.8 KB` | `27` |
| `BenchStatusSnapshot` | `446.0 ns` | `353.2 ns` | `1.26x` | `304 B` | `2` |

## 已知限制（Known Limitations）

- 子任务回调 `runFn` 采用协作式语义：返回 `false` 触发重启评估；返回 `true` 时若配置了 `healthFn` 则先执行健康探针，否则视为正常退出。若回调内部永久阻塞且不配合退出，Lin 运行时不支持强制抢占终止协程。
- `OneForAll` 策略下超过重启强度上限时，触发故障的子任务标记为 `.Tripped`，其余子任务停止为 `.Stopped`；`.Tripped` 状态在 `Stop()` 后会保留供事后排查，直至下次 `Start()` 重置。
- 控制协程使用短分片轮询（空闲 `2ms`、退避切片 `5ms`），以在 Linux 与 Windows 上提供稳定一致的停机响应延迟。
- `0.3.0` 暂不包含 `RestForOne` 与多层嵌套监督树。

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。
