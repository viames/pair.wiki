# Pair framework: CorsMiddleware

`Pair\Api\CorsMiddleware` handles CORS headers and preflight requests.

## Constructor

```php
new CorsMiddleware(array $options = [])
```

Supported options:

* `allowedOrigins` (default: `['*']`)
* `allowedMethods` (default: `GET, POST, PUT, DELETE, PATCH, OPTIONS`)
* `allowedHeaders` (default includes `Content-Type`, `Authorization`, `X-Requested-With`)
* `maxAge` (default: `86400`)

## Behavior

In `handle(Request $request, callable $next)`:

* sets CORS headers
* if request method is `OPTIONS`, returns HTTP `204` and exits
* otherwise forwards request to next middleware/action

## Implementation examples

Allow all origins:

```php
$this->middleware(new \Pair\Api\CorsMiddleware());
```

Allow specific origins only:

```php
$this->middleware(new \Pair\Api\CorsMiddleware([
    'allowedOrigins' => [
        'https://app.example.com',
        'https://admin.example.com'
    ],
    'allowedMethods' => ['GET', 'POST', 'PUT', 'PATCH', 'DELETE', 'OPTIONS'],
    'allowedHeaders' => ['Content-Type', 'Authorization', 'Idempotency-Key'],
    'maxAge' => 3600
]));
```

## Notes

* With wildcard origin (`*`), middleware returns `Access-Control-Allow-Origin: *`.
* With explicit origin list, middleware echoes matched origin and sends `Vary: Origin`.

See also: [MiddlewarePipeline](MiddlewarePipeline), [ThrottleMiddleware](ThrottleMiddleware), [API](API).
