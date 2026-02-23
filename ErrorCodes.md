# Pair framework: ErrorCodes

`Pair\Exceptions\ErrorCodes` contains framework error code constants used across exceptions and logs.

## How to use

Use constants when throwing Pair exceptions so logs and handling rules are consistent.

```php
use Pair\Exceptions\ErrorCodes;
use Pair\Exceptions\PairException;

throw new PairException('DB query failed', ErrorCodes::DB_QUERY_FAILED);
```

## Why it matters

Some codes are treated as critical and can escalate to `CriticalException`.

This keeps error-handling behavior deterministic across framework layers.

## Recommended pattern

* choose the most specific code available
* avoid magic numbers in throws/replies
* keep application-specific codes separate from framework-level constants

See also: [PairException](PairException), [CriticalException](CriticalException), [AppException](AppException), [ApiException](ApiException).
