# Pair framework: RateLimiter

`Pair\Api\RateLimiter` is a file-based limiter used by `ThrottleMiddleware`.

Storage:

* `TEMP_PATH/rate_limits/` (fallback to system temp if `TEMP_PATH` is not defined)
* one JSON record per key

## Constructor

```php
$limiter = new \Pair\Api\RateLimiter(60, 60);
```

Parameters:

* `maxAttempts`
* `decaySeconds`

## Main methods

### `tooManyAttempts(string $key): bool`

Returns true if key exceeded attempts in current window.

### `hit(string $key): int`

Increments attempts and returns remaining count.

Also emits response headers:

* `X-RateLimit-Limit`
* `X-RateLimit-Remaining`
* `X-RateLimit-Reset`

### `clear(string $key): void`

Deletes key record and resets limiter state.

## Typical integration

```php
$key = 'throttle:' . $request->ip();

if ($limiter->tooManyAttempts($key)) {
    ApiResponse::error('TOO_MANY_REQUESTS');
}

$limiter->hit($key);
```

## Notes

* No Redis/database dependency.
* Good default for small-medium deployments.
* For multi-node environments, use a centralized limiter layer.

See also: [Middleware](Middleware), [API](API).
