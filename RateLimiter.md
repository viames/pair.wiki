# Pair framework: RateLimiter

`Pair\Api\RateLimiter` is the storage engine used by `ThrottleMiddleware`.

It now uses a Redis-first strategy with automatic file-based fallback.

## Storage strategy

Primary storage:

* Redis, when `REDIS_HOST` is configured and `ext-redis` is available.

Automatic fallback:

* `TEMP_PATH/rate_limits/` (fallback to system temp if `TEMP_PATH` is not defined)
* one JSON record per logical key

Behavior notes:

* sliding-window logic instead of the old fixed `{count, expiresAt}` window
* atomic check/consume operations in Redis (Lua) and file fallback (`flock`)
* legacy file records are still honored during migration
* expired file entries are cleaned up opportunistically

## Constructor

```php
$limiter = new \Pair\Api\RateLimiter(60, 60);
```

Parameters:

* `maxAttempts`
* `decaySeconds`

## Main methods

### `attempt(string $key): RateLimitResult`

Atomically checks the current window and consumes the hit only when allowed.

```php
$result = $limiter->attempt('throttle:user:15');

if (!$result->allowed) {
    $result->applyHeaders();
    \Pair\Api\ApiResponse::error('TOO_MANY_REQUESTS', [
        'retryAfter' => $result->retryAfter,
        'resetAt' => $result->resetAt,
    ]);
}
```

### `tooManyAttempts(string $key): bool`

Read-only check for the current state.

### `hit(string $key): int`

Consumes a hit and returns remaining count.

This method also emits response headers for backward-compatible integrations.

### `clear(string $key): void`

Deletes key state from Redis and file fallback storage.

## `RateLimitResult`

`attempt()` returns a `Pair\Api\RateLimitResult` instance with:

* `allowed`
* `limit`
* `remaining`
* `resetAt`
* `retryAfter`
* `driver`

### `applyHeaders(): void`

Emits:

* `X-RateLimit-Limit`
* `X-RateLimit-Remaining`
* `X-RateLimit-Reset`
* `Retry-After` (only when blocked)

## Typical integration

```php
$limiter = new \Pair\Api\RateLimiter(60, 60);
$result = $limiter->attempt('throttle:bearer:' . hash('sha256', $token));
$result->applyHeaders();

if (!$result->allowed) {
    \Pair\Api\ApiResponse::error('TOO_MANY_REQUESTS', [
        'retryAfter' => $result->retryAfter,
        'resetAt' => $result->resetAt,
    ]);
}
```

## Frequent usage recipes

### Reset limiter after successful login challenge

```php
$key = 'throttle:login:' . $request->ip();

if ($loginSuccess) {
    $limiter->clear($key);
}
```

### Different limit profiles

```php
$publicLimiter = new \Pair\Api\RateLimiter(120, 60);
$strictLimiter = new \Pair\Api\RateLimiter(10, 60);
```

### Read which backend was used

```php
$result = $limiter->attempt('throttle:user:42');

if ($result->driver === 'redis') {
    // distributed/shared limit
}
```

## Example `.env`

```ini
PAIR_API_RATE_LIMIT_REDIS_PREFIX="pair:rate_limit:"
REDIS_HOST=127.0.0.1
REDIS_PORT=6379
REDIS_PASSWORD=
REDIS_DB=0
REDIS_TIMEOUT=1
```

If Redis is not configured or becomes unavailable during the request, `RateLimiter` transparently falls back to file storage.

## Common pitfalls

* Reusing the same logical key for unrelated traffic classes.
* Forgetting that file fallback is local to the current node.
* Assuming `REMOTE_ADDR` is safe behind proxies without `PAIR_TRUSTED_PROXIES`.
* Adding your own non-atomic `tooManyAttempts()` + `hit()` sequence when `attempt()` is the safer primitive.

See also: [ThrottleMiddleware](ThrottleMiddleware), [Middleware](Middleware), [Request](Request), [API](API).
