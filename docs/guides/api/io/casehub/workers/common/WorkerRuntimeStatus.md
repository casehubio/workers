# io.casehub.workers.common.WorkerRuntimeStatus

**Package:** `io.casehub.workers.common`

**Kind:** `enum`

Lifecycle status of a `WorkerRuntime`.

<p>Aligned with the status vocabulary used across CaseHub and Serverless
Workflow 1.0 where applicable. Workflow/task instances use
`WorkflowStatus` (PENDING, RUNNING, WAITING, COMPLETED, FAULTED,
CANCELLED, SUSPENDED); worker runtimes use a subset appropriate to an
executor lifecycle rather than a task instance lifecycle.

<p>Current states cover the initialization and shutdown lifecycle.
Future states may include:
<ul>
  <li>`SUSPENDED` — temporarily not accepting dispatches (e.g.,
      backpressure, maintenance window). Transitions: RUNNING → SUSPENDED
      → RUNNING.</li>
  <li>`DRAINING` — no new dispatches accepted, in-flight work
      completing before shutdown. Transition: RUNNING → DRAINING →
      STOPPED.</li>
</ul>

<p>When adding states, preserve the convention: states that accept new
dispatches are "active" (currently only `RUNNING`); states that
reject new dispatches are "inactive" (`PENDING`, `FAULTED`,
`STOPPED`).

## Enum Constants

### `FAULTED` (`io.casehub.workers.common.WorkerRuntimeStatus`)

Initialization failed or a runtime error made the worker unavailable.

### `PENDING` (`io.casehub.workers.common.WorkerRuntimeStatus`)

Configured but not yet initialized. Initial state.

### `RUNNING` (`io.casehub.workers.common.WorkerRuntimeStatus`)

Initialized and accepting dispatches.

### `STOPPED` (`io.casehub.workers.common.WorkerRuntimeStatus`)

Shutdown completed. Terminal state.

## Constructors

### `private WorkerRuntimeStatus()`

## Methods

### `public static io.casehub.workers.common.WorkerRuntimeStatus valueOf(java.lang.String name)`

#### Parameters

- `name` (`java.lang.String`)

### `public static io.casehub.workers.common.WorkerRuntimeStatus[] values()`
