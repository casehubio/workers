# io.casehub.workers.common.WorkerCallbackResource

**Package:** `io.casehub.workers.common`

**Kind:** `class`

## Fields

### `completionPublisher` (`io.casehub.workers.common.WorkflowCompletionPublisher`)

### `faultCallbackEvents` (`Event<io.casehub.workers.common.FaultCallbackEvent>`)

### `registry` (`io.casehub.workers.common.AsyncWorkerCompletionRegistry`)

## Constructors

### `public WorkerCallbackResource()`

## Methods

### `public Response complete(java.lang.String dispatchId, java.lang.String token, io.casehub.workers.common.WorkerCompletionPayload payload)`

#### Parameters

- `dispatchId` (`java.lang.String`)
- `token` (`java.lang.String`)
- `payload` (`io.casehub.workers.common.WorkerCompletionPayload`)
