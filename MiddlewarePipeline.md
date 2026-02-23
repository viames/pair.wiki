# Pair framework: MiddlewarePipeline

`Pair\Api\MiddlewarePipeline` executes API middleware in FIFO order.

It works with classes implementing `Pair\Api\Middleware`.

## When to use

Use the pipeline when you need deterministic request guards (CORS, throttling, auth, tenancy checks) before action logic.

## Public methods

### `add(Middleware $middleware): static`

Adds middleware to stack.

### `run(Request $request, callable $destination): void`

Builds nested callable chain and executes all middleware, then final destination.

## Execution order example

```php
$pipeline = new \Pair\Api\MiddlewarePipeline();

$pipeline->add(new FirstMiddleware());
$pipeline->add(new SecondMiddleware());

$pipeline->run($request, function () {
    // final action
});
```

Execution order:

1. `FirstMiddleware::handle()`
2. `SecondMiddleware::handle()`
3. destination callable

## Custom middleware implementation example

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

## Typical ApiController usage

```php
$this->middleware(new \Pair\Api\CorsMiddleware());
$this->middleware(new \Pair\Api\ThrottleMiddleware(120, 60));
$this->middleware(new RequireJsonMiddleware());

$this->runMiddleware(function () {
    ApiResponse::respond(['ok' => true]);
});
```

## Common pitfalls

* Middleware that never calls `$next($request)` (unintentional request blocking).
* Middleware that calls `$next()` multiple times.
* Side effects (headers/state) executed after destination already sent output.

See also: [Middleware](Middleware), [CorsMiddleware](CorsMiddleware), [ThrottleMiddleware](ThrottleMiddleware), [ApiController](ApiController).
