# Pair framework: API

Pair includes a native API layer designed for JSON endpoints with authentication helpers, middleware pipeline, automatic CRUD resources, throttling, CORS, idempotency, and OpenAPI generation helpers.

## Core classes

* `Pair\Api\ApiController`
* `Pair\Api\CrudController`
* `Pair\Api\Request`
* `Pair\Api\ApiResponse`
* `Pair\Api\Middleware` + `Pair\Api\MiddlewarePipeline`
* `Pair\Api\CorsMiddleware`
* `Pair\Api\ThrottleMiddleware` + `Pair\Api\RateLimiter` + `Pair\Api\RateLimitResult`
* `Pair\Api\Idempotency`
* `Pair\Api\Resource`
* `Pair\Api\QueryFilter`
* `Pair\Api\PasskeyController`
* `Pair\Services\PasskeyAuth`
* `Pair\Models\UserPasskey`

## Minimal API controller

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
        ApiResponse::respond(['ok' => true]);
    }

}
```

`parent::_init()` now initializes the request object, the middleware pipeline, and the default throttle middleware when `PAIR_API_RATE_LIMIT_ENABLED=true`.

## Automatic CRUD with `CrudController`

`CrudController` can register ActiveRecord models and expose REST-style endpoints automatically.

```php
<?php

namespace App\Modules\Api;

use Pair\Api\CrudController as BaseCrudController;
use App\Models\Faq;

class ApiController extends BaseCrudController {

    protected function _init(): void
    {
        parent::_init();
        $this->crud('faqs', Faq::class);
    }

}
```

Generated endpoints (for `faqs`):

* `GET /api/faqs`
* `GET /api/faqs/{id}`
* `POST /api/faqs`
* `PUT /api/faqs/{id}` (also `PATCH`)
* `DELETE /api/faqs/{id}`

## Request and response helpers

`Request` provides method/content-type/body/query access:

```php
$method = $this->request->method();
$isJson = $this->request->isJson();
$body = $this->request->json();
$status = $this->request->query('status');
$clientIp = $this->request->ip();
```

`ApiResponse` provides consistent JSON output:

```php
ApiResponse::respond(['saved' => true], 201);
ApiResponse::error('BAD_REQUEST', ['detail' => 'Invalid payload']);
ApiResponse::paginated($rows, $page, $perPage, $total);
```

## Rate limiting

Pair API throttling is enabled out of the box for `ApiController` through `ThrottleMiddleware`.

Current behavior:

* Redis is the primary backend when `REDIS_HOST` is configured and `ext-redis` is available.
* File storage in `TEMP_PATH/rate_limits/` is used automatically as fallback.
* Limits are evaluated with an atomic sliding window.
* Clients receive `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`, and `Retry-After` (when blocked).
* Keys are resolved by identity in this order: `sid`, bearer token, authenticated user, then client IP.

Example `.env`:

```ini
PAIR_API_RATE_LIMIT_ENABLED=true
PAIR_API_RATE_LIMIT_MAX_ATTEMPTS=60
PAIR_API_RATE_LIMIT_DECAY_SECONDS=60
PAIR_API_RATE_LIMIT_REDIS_PREFIX="pair:rate_limit:"
PAIR_TRUSTED_PROXIES=127.0.0.1,10.0.0.0/8
REDIS_HOST=127.0.0.1
REDIS_PORT=6379
REDIS_PASSWORD=
REDIS_DB=0
REDIS_TIMEOUT=1
```

Example `429` response handling on a client:

```js
const response = await fetch('/api/orders?sid=SESSION_ID');

if (response.status === 429) {
  console.log(response.headers.get('Retry-After'));
  console.log(response.headers.get('X-RateLimit-Reset'));
}
```

## Middleware pipeline

`ApiController` includes a middleware pipeline.

```php
protected function _init(): void
{
    parent::_init();

    // default throttle is already registered by parent::_init()
    $this->middleware(new \Pair\Api\CorsMiddleware());
}
```

Important: the default stack currently mounts the throttle first inside `parent::_init()`. Any middleware added later in `_init()` runs after it.

If you need a specific order, override `registerDefaultMiddleware()`.

```php
protected function registerDefaultMiddleware(): void
{
    $this->middleware(new \Pair\Api\CorsMiddleware());
    $this->middleware(new \Pair\Api\ThrottleMiddleware(60, 60));
}
```

If you need a second stricter limiter for a specific controller, add another `ThrottleMiddleware` after `parent::_init()`.

```php
protected function _init(): void
{
    parent::_init();
    $this->middleware(new \Pair\Api\ThrottleMiddleware(10, 60));
}
```

## Authentication helpers

Inside `ApiController`:

* `requireAuth()` requires an authenticated user.
* `requireBearer()` requires a bearer token.
* `getUser()` returns current user or `null`.
* `requireJsonPost()` validates method + JSON content-type + body.

## Idempotency for safe retries

Useful for replayed requests (mobile retries, offline queue replays, flaky networks):

```php
use Pair\Api\Idempotency;
use Pair\Api\ApiResponse;

Idempotency::respondIfDuplicate($this->request, 'orders:create');

$result = ['orderId' => 123, 'saved' => true];

Idempotency::storeResponse($this->request, 'orders:create', $result, 201);
ApiResponse::respond($result, 201);
```

## Passkey/WebAuthn endpoints

Pair provides `PasskeyController` for ready-to-use endpoints:

* `POST /api/passkey/login/options`
* `POST /api/passkey/login/verify`
* `POST /api/passkey/register/options` (requires authenticated session)
* `POST /api/passkey/register/verify` (requires authenticated session)
* `GET /api/passkey/list` (requires authenticated session)
* `DELETE /api/passkey/revoke/{id}` (requires authenticated session)

Minimal setup:

```php
class ApiController extends \Pair\Api\PasskeyController {}
```

Frontend integration is usually done with `PairPasskey.js`.

## End-to-end recipes

### Authenticated JSON endpoint with validation

```php
public function createOrderAction(): void
{
    $this->runMiddleware(function () {
        $this->requireAuth();
        $this->requireJsonPost();

        $data = $this->request->validate([
            'customerId' => 'required|int',
            'amount' => 'required|numeric|min:0.01',
            'currency' => 'required|string|max:3',
        ]);

        $order = new \App\Orm\Order();
        $order->customerId = (int)$data['customerId'];
        $order->amount = (float)$data['amount'];
        $order->currency = strtoupper((string)$data['currency']);

        if (!$order->store()) {
            ApiResponse::error('INVALID_OBJECT_DATA', ['errors' => $order->getErrors()]);
        }

        ApiResponse::respond(['id' => $order->getId()], 201);
    });
}
```

### Idempotent create endpoint

```php
public function createPaymentAction(): void
{
    $this->requireAuth();
    $this->requireJsonPost();

    Idempotency::respondIfDuplicate($this->request, 'payments:create');

    try {
        $payload = $this->request->validate([
            'orderId' => 'required|int',
            'amount' => 'required|numeric|min:0.01',
        ]);

        $result = ['paymentId' => 9911, 'orderId' => (int)$payload['orderId']];
        Idempotency::storeResponse($this->request, 'payments:create', $result, 201);
        ApiResponse::respond($result, 201);
    } catch (\Throwable $e) {
        Idempotency::clearProcessing($this->request, 'payments:create');
        throw $e;
    }
}
```

### Read headers after a throttled request

```bash
curl -i "https://example.test/api/orders?sid=SESSION_ID"
```

Expected headers when the limit is reached:

```text
HTTP/1.1 429 Too Many Requests
Retry-After: 32
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1710842892
```

## Common pitfalls

* Overriding `ApiController::_init()` and forgetting `parent::_init()`.
* Adding a second throttle middleware without realizing the default one is already active.
* Describing CORS-before-throttle as the default order when the real default stack mounts throttle first.
* Returning non-JSON output (`echo`/`print`) in API actions.
* Running `lockForUpdate()` logic without transaction control.
* Using idempotency key without `clearProcessing()` in failure paths.
* Trusting forwarded proxy headers without configuring `PAIR_TRUSTED_PROXIES`.

## OpenAPI helpers

Pair provides generators under:

* `Pair\Api\OpenApi\SpecGenerator`
* `Pair\Api\OpenApi\SchemaGenerator`

Use them to build machine-readable API docs from your resource/controller metadata.

## Related pages

* [Application](Application)
* [Router](Router)
* [ActiveRecord](ActiveRecord)
* [ApiController](ApiController)
* [ApiExposable](ApiExposable)
* [CrudController](CrudController)
* [Middleware](Middleware)
* [RateLimiter](RateLimiter)
* [ThrottleMiddleware](ThrottleMiddleware)
* [Request](Request)
* [PasskeyController](PasskeyController)
* [PasskeyAuth](PasskeyAuth)
