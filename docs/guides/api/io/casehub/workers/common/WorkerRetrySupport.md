# io.casehub.workers.common.WorkerRetrySupport

**Package:** `io.casehub.workers.common`

**Kind:** `class`

Shared retry building blocks for worker fault handlers. Extracted from
`CamelWorkerFaultEventHandler` so both Camel and HTTP (and future)
fault handlers can share retry infrastructure.

<p>Static methods (`.resolveRetryPolicy`, `.computeBackoffDelayMs`)
are pure logic. Instance methods (`.persistFailureLog`,
`.countFailedAttempts`, `.publishRetriesExhausted`) require CDI injection.

## Fields

### `HTTP_DATE` (`java.time.format.DateTimeFormatter`)

### `OBJECT_MAPPER` (`ObjectMapper`)

### `eventBus` (`EventBus`)

### `eventLogRepository` (`EventLogRepository`)

## Constructors

### `public WorkerRetrySupport()`

## Methods

### `public static long computeBackoffDelayMs(RetryPolicy policy, long attemptNumber)`

Computes the backoff delay in milliseconds for a given retry attempt.

<ul>
  <li>FIXED — returns baseDelay regardless of attempt number</li>
  <li>EXPONENTIAL — `baseDelay * 2^(attempt-1)`, capped at 30s</li>
  <li>EXPONENTIAL_WITH_JITTER — random in `[0, exponentialCap]`, capped at 30s</li>
</ul>

#### Parameters

- `policy` (`RetryPolicy`)
- `attemptNumber` (`long`)

### `public long countFailedAttempts(java.util.UUID caseId, java.lang.String workerId, java.lang.String inputDataHash, java.lang.String tenancyId)`

#### Parameters

- `caseId` (`java.util.UUID`)
- `workerId` (`java.lang.String`)
- `inputDataHash` (`java.lang.String`)
- `tenancyId` (`java.lang.String`)

### `public static java.lang.RuntimeException parseRetryAfter(java.lang.String retryAfter, int status, java.lang.String statusMessage)`

Parses a Retry-After header value (integer seconds or HTTP-date) and returns
`RetryAfterException` when parseable, or a generic `RuntimeException`
otherwise.

<ul>
  <li>Integer seconds → `RetryAfterException` with `retryAfterMs = seconds * 1000`</li>
  <li>HTTP-date → `RetryAfterException` with `retryAfterMs = max(0, delta)`</li>
  <li>Null, blank, or unparseable → generic `RuntimeException`</li>
</ul>

#### Parameters

- `retryAfter` (`java.lang.String`)
- `status` (`int`)
- `statusMessage` (`java.lang.String`)

### `public void persistFailureLog(CaseInstance instance, Worker worker, java.lang.String inputDataHash, java.lang.String errorMsg, java.lang.String tenancyId)`

#### Parameters

- `instance` (`CaseInstance`)
- `worker` (`Worker`)
- `inputDataHash` (`java.lang.String`)
- `errorMsg` (`java.lang.String`)
- `tenancyId` (`java.lang.String`)

### `public void publishRetriesExhausted(java.util.UUID caseId, java.lang.String workerId, java.lang.String inputDataHash, java.lang.String bindingName, java.lang.String tenancyId)`

Publishes a `WorkerRetriesExhaustedEvent` on the
`EventBusAddresses.WORKER_RETRIES_EXHAUSTED` address.

#### Parameters

- `caseId` (`java.util.UUID`)
- `workerId` (`java.lang.String`)
- `inputDataHash` (`java.lang.String`)
- `bindingName` (`java.lang.String`)
- `tenancyId` (`java.lang.String`)

### `public static RetryPolicy resolveRetryPolicy(Worker worker)`

Resolves the effective retry policy from a worker. Null-safe: falls back to
`new RetryPolicy()` (3 attempts, 10s FIXED) if the worker has no execution
policy or no retry policy.

#### Parameters

- `worker` (`Worker`)
