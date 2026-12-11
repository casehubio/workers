# io.casehub.workers.common.WorkerLifecycleOrchestrator

**Package:** `io.casehub.workers.common`

**Kind:** `class`

## Fields

### `LOG` (`Logger`)

### `runtimes` (`Instance<io.casehub.workers.common.WorkerRuntime>`)

## Constructors

### `public WorkerLifecycleOrchestrator()`

## Methods

### `void initializeAll(java.util.List<io.casehub.workers.common.WorkerRuntime> workerRuntimes)`

#### Parameters

- `workerRuntimes` (`java.util.List<io.casehub.workers.common.WorkerRuntime>`)

### `void onShutdown()`

### `void onStartup(StartupEvent ev)`

#### Parameters

- `ev` (`StartupEvent`)

### `void shutdownAll(java.util.List<io.casehub.workers.common.WorkerRuntime> workerRuntimes)`

#### Parameters

- `workerRuntimes` (`java.util.List<io.casehub.workers.common.WorkerRuntime>`)
