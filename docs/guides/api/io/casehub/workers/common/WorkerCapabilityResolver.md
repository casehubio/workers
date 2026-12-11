# io.casehub.workers.common.WorkerCapabilityResolver

**Package:** `io.casehub.workers.common`

**Kind:** `interface`

## Methods

### `public default boolean canResolve(java.lang.String capabilityTag, java.lang.String tenancyId)`

#### Parameters

- `capabilityTag` (`java.lang.String`)
- `tenancyId` (`java.lang.String`)

### `public abstract java.util.Set<java.lang.String> capabilities()`

### `public abstract java.util.Optional<java.lang.String> firstMatch(java.util.Set<java.lang.String> capabilities, java.lang.String tenancyId)`

#### Parameters

- `capabilities` (`java.util.Set<java.lang.String>`)
- `tenancyId` (`java.lang.String`)

### `public abstract T resolve(java.lang.String capabilityTag, java.lang.String tenancyId)`

#### Parameters

- `capabilityTag` (`java.lang.String`)
- `tenancyId` (`java.lang.String`)
