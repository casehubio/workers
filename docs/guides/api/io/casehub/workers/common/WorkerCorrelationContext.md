# io.casehub.workers.common.WorkerCorrelationContext

**Package:** `io.casehub.workers.common`

**Kind:** `record`

## Fields

### `bindingName` (`java.lang.String`)

### `caseInstance` (`CaseInstance`)

### `idempotency` (`java.lang.String`)

### `tenancyId` (`java.lang.String`)

### `worker` (`Worker`)

## Record Components

### `bindingName` (`java.lang.String`)

### `caseInstance` (`CaseInstance`)

### `idempotency` (`java.lang.String`)

### `tenancyId` (`java.lang.String`)

### `worker` (`Worker`)

## Constructors

### `public WorkerCorrelationContext(CaseInstance caseInstance, Worker worker, java.lang.String idempotency, java.lang.String tenancyId, java.lang.String bindingName)`

#### Parameters

- `caseInstance` (`CaseInstance`)
- `worker` (`Worker`)
- `idempotency` (`java.lang.String`)
- `tenancyId` (`java.lang.String`)
- `bindingName` (`java.lang.String`)

## Methods

### `public java.lang.String bindingName()`

### `public CaseInstance caseInstance()`

### `public final boolean equals(java.lang.Object o)`

#### Parameters

- `o` (`java.lang.Object`)

### `public final int hashCode()`

### `public java.lang.String idempotency()`

### `public java.lang.String tenancyId()`

### `public final java.lang.String toString()`

### `public Worker worker()`
