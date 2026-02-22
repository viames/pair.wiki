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
$this->middleware(new \Pair\Api\CorsMiddleware());
$this->middleware(new \Pair\Api\ThrottleMiddleware(60, 60));

$this->runMiddleware(function () {
    // endpoint logic
});
```

Execution order is FIFO (first added = first executed).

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

Uses `RateLimiter` to limit request frequency by IP.

```php
new \Pair\Api\ThrottleMiddleware(120, 60); // 120 req per 60s
```

When limit is exceeded -> `TOO_MANY_REQUESTS`.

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

See also: [RateLimiter](RateLimiter), [Request](Request), [API](API).
