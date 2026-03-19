# Pair framework: ThrottleMiddleware

`Pair\Api\ThrottleMiddleware` applies request throttling using `RateLimiter`.

## When to use

Use this middleware to protect APIs from burst abuse and accidental high-frequency client retries.

`ApiController` already registers one default throttle middleware when `PAIR_API_RATE_LIMIT_ENABLED=true`.

## Constructor

```php
new ThrottleMiddleware(int $maxAttempts = 60, int $decaySeconds = 60)
```

Example:

```php
$this->middleware(new \Pair\Api\ThrottleMiddleware(120, 60));
```

This allows up to 120 requests per 60 seconds for the resolved client identity.

## Identity strategy

The middleware builds the key from the most stable identity available:

1. `sid` query parameter
2. bearer token
3. authenticated user
4. client IP (`Request::ip()`)

Sensitive credentials are hashed before they are used inside the rate-limit key.

## Behavior

In `handle(Request $request, callable $next)`:

1. resolves the best available client identity
2. calls `RateLimiter::attempt()` atomically
3. emits `X-RateLimit-*` headers
4. if exceeded, returns `TOO_MANY_REQUESTS` (HTTP `429`) with `Retry-After`
5. otherwise forwards the request

## Integration example

```php
protected function _init(): void
{
    parent::_init();

    // default throttle is already present
    $this->middleware(new \Pair\Api\CorsMiddleware());
}

public function usersAction(): void
{
    $this->runMiddleware(function () {
        ApiResponse::respond(['users' => []]);
    });
}
```

## Add a stricter limiter to a sensitive controller

```php
protected function _init(): void
{
    parent::_init();
    $this->middleware(new \Pair\Api\ThrottleMiddleware(10, 60));
}
```

This pattern keeps the default global throttle and adds a second, tighter limit for the same request path.

## Example `429` response

```text
HTTP/1.1 429 Too Many Requests
Retry-After: 15
X-RateLimit-Limit: 10
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1710842892
```

## Notes

* Redis is used automatically when configured.
* File storage remains the fallback for single-node or degraded mode.
* `Request::ip()` is proxy-aware only for configured trusted proxies.

## Common pitfalls

* Adding a custom throttle and forgetting the default one is already active.
* Reusing one generic throttle policy for all endpoints when sensitive routes need stricter limits.
* Trusting `X-Forwarded-For` without setting `PAIR_TRUSTED_PROXIES`.
* Forgetting client retry/backoff strategy after `429` responses.

See also: [RateLimiter](RateLimiter), [MiddlewarePipeline](MiddlewarePipeline), [Request](Request), [CorsMiddleware](CorsMiddleware).
