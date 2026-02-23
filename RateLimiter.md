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

## Frequent usage recipes

### Per-route throttling key

```php
$routeKey = ($_SERVER['REQUEST_METHOD'] ?? 'GET') . ':' . ($_SERVER['REQUEST_URI'] ?? '/');
$key = 'throttle:' . $request->ip() . ':' . $routeKey;

if ($limiter->tooManyAttempts($key)) {
    \Pair\Api\ApiResponse::error('TOO_MANY_REQUESTS');
}

$remaining = $limiter->hit($key);
```

### Reset limiter after successful challenge/login

```php
$key = 'throttle:login:' . $request->ip();

if ($loginSuccess) {
    $limiter->clear($key);
}
```

### Different limit profiles

```php
$publicLimiter = new \Pair\Api\RateLimiter(120, 60);   // public endpoints
$strictLimiter = new \Pair\Api\RateLimiter(10, 60);    // sensitive endpoints
```

## Notes

* No Redis/database dependency.
* Good default for small-medium deployments.
* For multi-node environments, use a centralized limiter layer.

## Common pitfalls

* Reusing the same key for very different endpoints.
* Not accounting for reverse proxy IP forwarding strategy.
* Assuming file-based counters are enough for high-scale multi-node clusters.

See also: [Middleware](Middleware), [API](API).
