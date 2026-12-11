# io.casehub.workers.common.FaultCallbackEvent

**Package:** `io.casehub.workers.common`

**Kind:** `record`

## Fields

### `cause` (`java.lang.Throwable`)

### `pending` (`io.casehub.workers.common.PendingCompletion`)

## Record Components

### `cause` (`java.lang.Throwable`)

### `pending` (`io.casehub.workers.common.PendingCompletion`)

## Constructors

### `public FaultCallbackEvent(io.casehub.workers.common.PendingCompletion pending, java.lang.Throwable cause)`

#### Parameters

- `pending` (`io.casehub.workers.common.PendingCompletion`)
- `cause` (`java.lang.Throwable`)

## Methods

### `public java.lang.Throwable cause()`

### `public final boolean equals(java.lang.Object o)`

#### Parameters

- `o` (`java.lang.Object`)

### `public final int hashCode()`

### `public io.casehub.workers.common.PendingCompletion pending()`

### `public final java.lang.String toString()`
