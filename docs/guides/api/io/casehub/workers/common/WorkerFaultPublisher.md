# io.casehub.workers.common.WorkerFaultPublisher

**Package:** `io.casehub.workers.common`

**Kind:** `class`

## Fields

### `eventBus` (`EventBus`)

## Constructors

### `public WorkerFaultPublisher()`

## Methods

### `public void fault(io.casehub.workers.common.PendingCompletion pending, java.lang.Throwable cause)`

#### Parameters

- `pending` (`io.casehub.workers.common.PendingCompletion`)
- `cause` (`java.lang.Throwable`)

### `public void fault(java.lang.String faultAddress, io.casehub.workers.common.WorkerCorrelationContext ctx, Capability capability, java.lang.Long eventLogId, java.lang.Throwable cause)`

#### Parameters

- `faultAddress` (`java.lang.String`)
- `ctx` (`io.casehub.workers.common.WorkerCorrelationContext`)
- `capability` (`Capability`)
- `eventLogId` (`java.lang.Long`)
- `cause` (`java.lang.Throwable`)
