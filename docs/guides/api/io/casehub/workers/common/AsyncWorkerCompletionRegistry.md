# io.casehub.workers.common.AsyncWorkerCompletionRegistry

**Package:** `io.casehub.workers.common`

**Kind:** `class`

## Fields

### `expiryEvents` (`Event<io.casehub.workers.common.CompletionExpiredEvent>`)

### `pending` (`java.util.concurrent.ConcurrentHashMap<java.lang.String,io.casehub.workers.common.PendingCompletion>`)

## Constructors

### `public AsyncWorkerCompletionRegistry()`

## Methods

### `public java.util.Optional<io.casehub.workers.common.PendingCompletion> complete(java.lang.String dispatchId)`

#### Parameters

- `dispatchId` (`java.lang.String`)

### `public int countByWorkerName(java.lang.String workerName)`

#### Parameters

- `workerName` (`java.lang.String`)

### `void expireStale()`

### `public io.casehub.workers.common.PendingCompletion register(java.lang.String workerType, java.lang.String faultAddress, io.casehub.workers.common.WorkerCorrelationContext ctx, Capability capability, java.lang.Long eventLogId, java.time.Duration ttl, java.util.Map<java.lang.String,java.lang.String> provisionerMeta)`

#### Parameters

- `workerType` (`java.lang.String`)
- `faultAddress` (`java.lang.String`)
- `ctx` (`io.casehub.workers.common.WorkerCorrelationContext`)
- `capability` (`Capability`)
- `eventLogId` (`java.lang.Long`)
- `ttl` (`java.time.Duration`)
- `provisionerMeta` (`java.util.Map<java.lang.String,java.lang.String>`)
