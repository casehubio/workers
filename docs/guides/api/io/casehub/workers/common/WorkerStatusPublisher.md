# io.casehub.workers.common.WorkerStatusPublisher

**Package:** `io.casehub.workers.common`

**Kind:** `class`

## Fields

### `workerStatusListener` (`WorkerStatusListener`)

## Constructors

### `public WorkerStatusPublisher()`

## Methods

### `public void onWorkerCompleted(java.lang.String dispatchId, WorkResult result)`

#### Parameters

- `dispatchId` (`java.lang.String`)
- `result` (`WorkResult`)

### `public void onWorkerStalled(java.lang.String dispatchId)`

#### Parameters

- `dispatchId` (`java.lang.String`)

### `public void onWorkerStarted(java.lang.String dispatchId, java.util.Map<java.lang.String,java.lang.String> sessionMeta)`

#### Parameters

- `dispatchId` (`java.lang.String`)
- `sessionMeta` (`java.util.Map<java.lang.String,java.lang.String>`)
