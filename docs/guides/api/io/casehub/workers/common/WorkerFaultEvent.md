# io.casehub.workers.common.WorkerFaultEvent

**Package:** `io.casehub.workers.common`

**Kind:** `record`

## Fields

### `bindingName` (`java.lang.String`)

### `capability` (`Capability`)

### `caseInstance` (`CaseInstance`)

### `cause` (`java.lang.Throwable`)

### `eventLogId` (`java.lang.String`)

### `inputDataHash` (`java.lang.String`)

### `worker` (`Worker`)

## Record Components

### `bindingName` (`java.lang.String`)

### `capability` (`Capability`)

### `caseInstance` (`CaseInstance`)

### `cause` (`java.lang.Throwable`)

### `eventLogId` (`java.lang.String`)

### `inputDataHash` (`java.lang.String`)

### `worker` (`Worker`)

## Constructors

### `public WorkerFaultEvent(CaseInstance caseInstance, Worker worker, Capability capability, java.lang.String inputDataHash, java.lang.String eventLogId, java.lang.Throwable cause, java.lang.String bindingName)`

#### Parameters

- `caseInstance` (`CaseInstance`)
- `worker` (`Worker`)
- `capability` (`Capability`)
- `inputDataHash` (`java.lang.String`)
- `eventLogId` (`java.lang.String`)
- `cause` (`java.lang.Throwable`)
- `bindingName` (`java.lang.String`)

## Methods

### `public java.lang.String bindingName()`

### `public Capability capability()`

### `public CaseInstance caseInstance()`

### `public java.lang.Throwable cause()`

### `public final boolean equals(java.lang.Object o)`

#### Parameters

- `o` (`java.lang.Object`)

### `public java.lang.String eventLogId()`

### `public final int hashCode()`

### `public java.lang.String inputDataHash()`

### `public final java.lang.String toString()`

### `public Worker worker()`
