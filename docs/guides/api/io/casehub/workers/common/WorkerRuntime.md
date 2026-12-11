# io.casehub.workers.common.WorkerRuntime

**Package:** `io.casehub.workers.common`

**Kind:** `interface`

Lifecycle contract for a worker runtime — the infrastructure that executes
dispatched work for a specific worker type.

<p>A `WorkerRuntime` is an <em>executor</em>, not a task instance.
It boots, discovers what it can execute, accepts dispatches, and eventually
shuts down. Contrast with `WorkerStatusListener`, which tracks
individual dispatch (task-instance) lifecycle events
(`onWorkerStarted`, `onWorkerCompleted`, `onWorkerStalled`).

<h3>Relationship to other SPIs</h3>
<ul>
  <li>`ReactiveWorkerProvisioner` — capability probe at case
      planning time. Provisioner implementations delegate to their
      module's resolver, which is populated during
      `.initialize()`. The provisioner does not call
      `.capabilities()` directly.</li>
  <li>`WorkerExecutionManager` — dispatch at execution time. Uses
      the worker module's internal resolver (e.g., `McpServerResolver`)
      to route a capability tag to a concrete target.</li>
  <li>`WorkerStatusListener` / `ReactiveWorkerStatusListener`
      — per-dispatch status callbacks. Orthogonal to runtime lifecycle.</li>
</ul>

<h3>Terminology alignment</h3>
<p>The status vocabulary draws from Serverless Workflow 1.0
(`WorkflowStatus`) and CaseHub's own `CaseStatus` /
`PlanItemStatus`. Where a concept maps directly (PENDING, RUNNING,
FAULTED), the same name is used. Where worker runtimes have concerns
that task instances do not (capability discovery, connection pooling,
session management), worker-specific terms are introduced.

<h3>Future lifecycle methods</h3>
<p>Methods that may be added as consumers emerge:
<ul>
  <li>`suspend()` / `resume()` — RUNNING ↔ SUSPENDED,
      for backpressure or maintenance windows.</li>
  <li>`healthCheck()` — liveness/readiness probe, returning
      current status plus diagnostics.</li>
  <li>`drain()` — stop accepting new dispatches, wait for
      in-flight work to complete, then transition to STOPPED.</li>
</ul>

<h3>Implementation notes</h3>
<p>Implementations must be `@ApplicationScoped`. The runtime
orchestrator discovers all `WorkerRuntime` beans via CDI and
calls `.initialize()` at application startup. Implementations
must be safe to call from the Vert.x event loop — avoid blocking
operations or use `emitOn(Infrastructure.getDefaultWorkerPool())`
where necessary.

## Methods

### `public abstract java.util.Set<java.lang.String> capabilities()`

Returns the set of capability tags this worker can handle.

<p>Valid after `.initialize()` succeeds. The orchestrator
calls this after initialization to log discovered capabilities.
Provisioner implementations typically delegate to their module's
resolver (e.g., `McpServerResolver.capabilities()`) which
is populated during `.initialize()`.

<p>For config-driven workers this returns the statically
configured set. For discovery-capable workers (e.g., MCP via
`tools/list`), this returns dynamically discovered
capabilities merged with any config-declared ones.

<p>Synchronous — reads from an in-memory map populated during
`.initialize()`. Consistent with `.workerType()` and
`.status()` which are also synchronous state queries.

### `public abstract Uni<java.lang.Void> initialize()`

Boot the worker runtime: load configuration, establish connections,
discover capabilities.

<p>Transitions: `PENDING \u2192 RUNNING` on success,
`PENDING \u2192 FAULTED` on failure. Calling `initialize()`
on a runtime that is already `RUNNING` is a no-op. Calling
`initialize()` on a `FAULTED` runtime retries
initialization (enabling recovery without application restart).

<p>For workers with external connectivity (e.g., MCP session
initialization, remote endpoint health checks), this method
performs the initial handshake. Capability discovery (e.g.,
MCP `tools/list`) also happens inside this method.
After `initialize()` completes, `.capabilities()`
returns the full set.

### `public abstract Uni<java.lang.Void> shutdown()`

Release resources held by this worker runtime: close sessions,
return connections, cancel timers.

<p>Transitions to `STOPPED` on completion. Called at
application shutdown. Implementations should be best-effort —
log failures but do not throw.

### `public abstract io.casehub.workers.common.WorkerRuntimeStatus status()`

Current lifecycle status. Reflects initialization outcome and
shutdown state only. Post-initialization failures (server
unreachability, connection errors) are handled by the per-dispatch
fault pipeline and do not change runtime status. A future
`healthCheck()` method could surface runtime-level
degradation.

### `public abstract java.lang.String workerType()`

Worker type discriminator — e.g., `"mcp"`, `"http"`,
`"camel"`, `"github-actions"`. Must match the value
used in `PendingCompletion.workerType()` and CDI event
filtering.
