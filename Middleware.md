# Pair framework: Middleware (API)

Pair API middleware is based on `Pair\Api\Middleware` + `Pair\Api\MiddlewarePipeline`.

Each middleware receives:

* `Request $request`
* `callable $next`

and can:

* continue pipeline (`$next($request)`)
* short-circuit with immediate response

## Interface

```php
interface Middleware {
    public function handle(Request $request, callable $next): void;
}
```

## Pipeline usage in controller

```php
protected function _init(): void
{
    parent::_init();

    // default throttle is already mounted by ApiController
    $this->middleware(new \Pair\Api\CorsMiddleware());
}
```

Execution order is FIFO (first added = first executed).

Important: `ApiController` currently mounts the default throttle inside `parent::_init()`, so middleware added later in `_init()` runs after it.

If you need a custom order, override `registerDefaultMiddleware()`.

```php
protected function registerDefaultMiddleware(): void
{
    $this->middleware(new \Pair\Api\CorsMiddleware());
    $this->middleware(new \Pair\Api\ThrottleMiddleware(60, 60));
}
```

## Built-in middleware

### `CorsMiddleware`

Configurable options:

* `allowedOrigins` (default `['*']`)
* `allowedMethods` (default `GET,POST,PUT,DELETE,PATCH,OPTIONS`)
* `allowedHeaders` (default includes `Content-Type`, `Authorization`)
* `maxAge` (default `86400`)

Behavior:

* sets CORS headers
* handles preflight `OPTIONS` returning HTTP `204`

### `ThrottleMiddleware`

Uses `RateLimiter` to limit request frequency by the best available identity (`sid`, bearer token, authenticated user, then IP).

```php
new \Pair\Api\ThrottleMiddleware(120, 60); // 120 req per 60s
```

When limit is exceeded, Pair returns `TOO_MANY_REQUESTS` with HTTP `429`, `Retry-After`, and `X-RateLimit-*` headers.

## Custom middleware example

```php
use Pair\Api\Middleware;
use Pair\Api\Request;
use Pair\Api\ApiResponse;

class RequireJsonMiddleware implements Middleware {

    public function handle(Request $request, callable $next): void
    {
        if (!$request->isJson()) {
            ApiResponse::error('UNSUPPORTED_MEDIA_TYPE');
        }

        $next($request);
    }

}
```

## Additional middleware examples

### Require Bearer token header

```php
use Pair\Api\Middleware;
use Pair\Api\Request;
use Pair\Api\ApiResponse;

class RequireBearerMiddleware implements Middleware {

    public function handle(Request $request, callable $next): void
    {
        if (!$request->bearerToken()) {
            ApiResponse::error('AUTH_TOKEN_MISSING');
        }

        $next($request);
    }
}
```

### Require custom tenant header

```php
class RequireTenantMiddleware implements \Pair\Api\Middleware {

    public function handle(\Pair\Api\Request $request, callable $next): void
    {
        $tenant = $request->header('X-Tenant-Id');

        if (!$tenant) {
            \Pair\Api\ApiResponse::error('BAD_REQUEST', [
                'detail' => 'Missing X-Tenant-Id header'
            ]);
        }

        $next($request);
    }
}
```

## End-to-end usage pattern

```php
protected function _init(): void
{
    parent::_init();

    $this->middleware(new \Pair\Api\CorsMiddleware());
    $this->middleware(new RequireBearerMiddleware());
}

public function ordersAction(): void
{
    $this->runMiddleware(function () {
        \Pair\Api\ApiResponse::respond(['ok' => true]);
    });
}
```

## Common pitfalls

* Calling `$next()` more than once inside a middleware.
* Mutating global state in middleware without clear ownership.
* Adding a second throttle middleware without accounting for the default one.
* Assuming CORS runs before the default throttle when you only append middleware after `parent::_init()`.
* Putting CORS middleware after auth/throttle when preflight should short-circuit first.

See also: [RateLimiter](RateLimiter), [ThrottleMiddleware](ThrottleMiddleware), [Request](Request), [API](API).
