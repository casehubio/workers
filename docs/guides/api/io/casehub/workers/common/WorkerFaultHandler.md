# io.casehub.workers.common.WorkerFaultHandler

**Package:** `io.casehub.workers.common`

**Kind:** `class`

## Fields

### `LOG` (`Logger`)

### `MAP_TYPE` (`TypeReference<java.util.Map<java.lang.String,java.lang.Object>>`)

### `OBJECT_MAPPER` (`ObjectMapper`)

### `eventLogRepository` (`EventLogRepository`)

### `retrySupport` (`io.casehub.workers.common.WorkerRetrySupport`)

### `vertx` (`Vertx`)

### `workerExecutionManager` (`WorkerExecutionManager`)

## Constructors

### `public WorkerFaultHandler()`

## Methods

### `public void handleFault(io.casehub.workers.common.WorkerFaultEvent event)`

#### Parameters

- `event` (`io.casehub.workers.common.WorkerFaultEvent`)

### `private void reloadAndResubmit(io.casehub.workers.common.WorkerFaultEvent event, long delayMs)`

#### Parameters

- `event` (`io.casehub.workers.common.WorkerFaultEvent`)
- `delayMs` (`long`)
