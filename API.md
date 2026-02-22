# Pair framework: API

Pair includes a native API layer designed for JSON endpoints with authentication helpers, middleware pipeline, automatic CRUD resources, throttling, CORS, idempotency, and OpenAPI generation helpers.

## Core classes

* `Pair\Api\ApiController`
* `Pair\Api\CrudController`
* `Pair\Api\Request`
* `Pair\Api\ApiResponse`
* `Pair\Api\Middleware` + `Pair\Api\MiddlewarePipeline`
* `Pair\Api\CorsMiddleware`
* `Pair\Api\ThrottleMiddleware` + `Pair\Api\RateLimiter`
* `Pair\Api\Idempotency`
* `Pair\Api\Resource`
* `Pair\Api\QueryFilter`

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
```

`ApiResponse` provides consistent JSON output:

```php
ApiResponse::respond(['saved' => true], 201);
ApiResponse::error('BAD_REQUEST', ['detail' => 'Invalid payload']);
ApiResponse::paginated($rows, $page, $perPage, $total);
```

## Middleware pipeline

`ApiController` includes a middleware pipeline:

```php
$this->middleware(new \Pair\Api\CorsMiddleware());
$this->middleware(new \Pair\Api\ThrottleMiddleware(60, 60));

$this->runMiddleware(function () {
    // action code
});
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
* [Request](Request)
* [ApiResponse](ApiResponse)
* [Idempotency](Idempotency)
* [QueryFilter](QueryFilter)
* [Middleware](Middleware)
* [MiddlewarePipeline](MiddlewarePipeline)
* [CorsMiddleware](CorsMiddleware)
* [ThrottleMiddleware](ThrottleMiddleware)
* [Resource](Resource)
* [RateLimiter](RateLimiter)
* [Query](Query)
* [Database](Database)
* [PairPush.js](PairPush.js)
* [PWA](PWA)
