# Pair framework: ThrottleMiddleware

`Pair\Api\ThrottleMiddleware` applies per-IP request throttling using `RateLimiter`.

## When to use

Use this middleware to protect APIs from burst abuse and accidental high-frequency client retries.

## Constructor

```php
new ThrottleMiddleware(int $maxAttempts = 60, int $decaySeconds = 60)
```

Example:

```php
$this->middleware(new \Pair\Api\ThrottleMiddleware(120, 60));
```

This allows up to 120 requests per 60 seconds per client IP.

## Behavior

In `handle(Request $request, callable $next)`:

1. builds key: `throttle:<client-ip>`
2. checks `tooManyAttempts()`
3. if exceeded, returns `TOO_MANY_REQUESTS` error (HTTP 429)
4. otherwise registers hit and forwards request

Rate-limit headers are emitted by `RateLimiter::hit()`.

## Integration example

```php
protected function _init(): void
{
    parent::_init();

    $this->middleware(new \Pair\Api\CorsMiddleware());
    $this->middleware(new \Pair\Api\ThrottleMiddleware(100, 60));
}

public function usersAction(): void
{
    $this->runMiddleware(function () {
        ApiResponse::respond(['users' => []]);
    });
}
```

## Notes

* Current strategy keys only by IP.
* For authenticated APIs, you can create a custom middleware to key by user/token instead.

## Common pitfalls

* Reusing one generic throttle policy for all endpoints (sensitive routes usually need stricter limits).
* Keying only by IP in environments with shared proxies/NAT without additional discrimination.
* Forgetting client retry/backoff strategy after 429 responses.

See also: [RateLimiter](RateLimiter), [MiddlewarePipeline](MiddlewarePipeline), [CorsMiddleware](CorsMiddleware).
