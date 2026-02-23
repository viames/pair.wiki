# Pair framework: ApiController

`Pair\Api\ApiController` is the base class for JSON API modules.

It extends `Pair\Core\Controller` and adds request parsing, auth helpers, and middleware pipeline support.

## When to use

Use `ApiController` as the base for endpoints that return JSON only and need centralized auth/request/middleware behavior.

## Initialization

When overriding `_init()`, call parent first:

```php
protected function _init(): void
{
    parent::_init();
    // custom API setup
}
```

`parent::_init()` initializes:

* `$this->request` (`Pair\Api\Request`)
* middleware pipeline (`Pair\Api\MiddlewarePipeline`)

## Main methods

### `setBearerToken(string $bearerToken): void`

Stores bearer token on controller.

### `setSession(Session $session): void`

Stores current authenticated session object.

### `getUser(): ?User`

Returns current authenticated user from `Application::getInstance()->currentUser`, or `null`.

### `requireAuth(): User`

Requires an authenticated user.

If missing, sends:

```php
ApiResponse::error('UNAUTHORIZED');
```

### `requireBearer(): string`

Requires bearer token previously set on controller.

If missing, sends:

```php
ApiResponse::error('AUTH_TOKEN_MISSING');
```

### `getJsonBody(): mixed`

Proxy to `$this->request->json()`.

### `requireJsonPost(): mixed`

Validates all of the following:

* HTTP method is `POST`
* content-type is JSON
* body contains valid JSON

On failure, returns API error (`METHOD_NOT_ALLOWED`, `UNSUPPORTED_MEDIA_TYPE`, or `BAD_REQUEST`).

## Middleware integration

### `middleware(Middleware $middleware): void`

Adds middleware to pipeline.

### `runMiddleware(callable $destination): void`

Runs all middleware in FIFO order, then runs destination action.

```php
$this->middleware(new \Pair\Api\CorsMiddleware());
$this->middleware(new \Pair\Api\ThrottleMiddleware(60, 60));

$this->runMiddleware(function () {
    ApiResponse::respond(['ok' => true]);
});
```

## Missing action fallback

### `__call(mixed $name, mixed $arguments): void`

When an API action does not exist, `ApiController` returns a `NOT_FOUND` error payload.

## Example controller

```php
<?php

namespace App\Modules\Api;

use Pair\Api\ApiController as BaseApiController;
use Pair\Api\ApiResponse;

class ApiController extends BaseApiController {

    protected function _init(): void
    {
        parent::_init();
    }

    public function healthAction(): void
    {
        $this->runMiddleware(function () {
            ApiResponse::respond(['ok' => true]);
        });
    }

}
```

## Frequent usage recipes

### Authenticated endpoint

```php
public function profileAction(): void
{
    $this->runMiddleware(function () {
        $user = $this->requireAuth();
        ApiResponse::respond($user->toArray());
    });
}
```

### Strict JSON POST endpoint

```php
public function loginAction(): void
{
    $payload = $this->requireJsonPost();

    $data = $this->request->validate([
        'email' => 'required|email',
        'password' => 'required|string|min:8',
    ]);

    ApiResponse::respond(['ok' => true, 'email' => $data['email']]);
}
```

## Common pitfalls

* Overriding `_init()` without `parent::_init()`.
* Mixing HTML redirects/views in API actions.
* Calling `requireBearer()` before setting bearer token from your auth flow.

See also: [API](API), [Request](Request), [ApiResponse](ApiResponse), [Middleware](Middleware).
