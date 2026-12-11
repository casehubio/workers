# io.casehub.workers.common.PendingCompletion

**Package:** `io.casehub.workers.common`

**Kind:** `record`

## Fields

### `callbackToken` (`java.lang.String`)

### `capability` (`Capability`)

### `correlationContext` (`io.casehub.workers.common.WorkerCorrelationContext`)

### `dispatchId` (`java.lang.String`)

### `eventLogId` (`java.lang.Long`)

### `expiresAt` (`java.time.Instant`)

### `faultAddress` (`java.lang.String`)

### `provisionerMeta` (`java.util.Map<java.lang.String,java.lang.String>`)

### `registeredAt` (`java.time.Instant`)

### `workerType` (`java.lang.String`)

## Record Components

### `callbackToken` (`java.lang.String`)

### `capability` (`Capability`)

### `correlationContext` (`io.casehub.workers.common.WorkerCorrelationContext`)

### `dispatchId` (`java.lang.String`)

### `eventLogId` (`java.lang.Long`)

### `expiresAt` (`java.time.Instant`)

### `faultAddress` (`java.lang.String`)

### `provisionerMeta` (`java.util.Map<java.lang.String,java.lang.String>`)

### `registeredAt` (`java.time.Instant`)

### `workerType` (`java.lang.String`)

## Constructors

### `public PendingCompletion(java.lang.String dispatchId, java.lang.String workerType, java.lang.String faultAddress, io.casehub.workers.common.WorkerCorrelationContext correlationContext, java.lang.String callbackToken, Capability capability, java.lang.Long eventLogId, java.time.Instant registeredAt, java.time.Instant expiresAt, java.util.Map<java.lang.String,java.lang.String> provisionerMeta)`

#### Parameters

- `dispatchId` (`java.lang.String`)
- `workerType` (`java.lang.String`)
- `faultAddress` (`java.lang.String`)
- `correlationContext` (`io.casehub.workers.common.WorkerCorrelationContext`)
- `callbackToken` (`java.lang.String`)
- `capability` (`Capability`)
- `eventLogId` (`java.lang.Long`)
- `registeredAt` (`java.time.Instant`)
- `expiresAt` (`java.time.Instant`)
- `provisionerMeta` (`java.util.Map<java.lang.String,java.lang.String>`)

## Methods

### `public java.lang.String callbackToken()`

### `public Capability capability()`

### `public io.casehub.workers.common.WorkerCorrelationContext correlationContext()`

### `public java.lang.String dispatchId()`

### `public final boolean equals(java.lang.Object o)`

#### Parameters

- `o` (`java.lang.Object`)

### `public java.lang.Long eventLogId()`

### `public java.time.Instant expiresAt()`

### `public java.lang.String faultAddress()`

### `public final int hashCode()`

### `public java.util.Map<java.lang.String,java.lang.String> provisionerMeta()`

### `public java.time.Instant registeredAt()`

### `public final java.lang.String toString()`

### `public java.lang.String workerType()`
