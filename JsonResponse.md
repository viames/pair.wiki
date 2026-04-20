# Pair framework: JsonResponse

`Pair\Http\JsonResponse` is the explicit JSON response object for Pair v4 controllers.

Use it when an action should return a `ResponseInterface` instead of sending JSON immediately through legacy helpers.

## Constructor

### `new JsonResponse(mixed $payload, int $httpCode = 200)`

Arguments:

* `payload`: JSON payload to emit. Arrays, objects, read models, scalar values, and `null` are accepted.
* `httpCode`: HTTP status code.

Example:

```php
use Pair\Http\JsonResponse;

return new JsonResponse(['saved' => true], 201);
```

Read-model payloads are converted to arrays before JSON encoding.

## Behavior

* `send()` emits `Content-Type: application/json`.
* Empty payloads keep the historical promotion to HTTP `204`.
* `send()` does not terminate execution by itself; the v4 dispatcher sends the response and then finishes the request.
* Legacy `ApiResponse::respond()`, `error()`, `success()`, and `paginated()` still terminate after sending to preserve their old contract.

## Scalar Payloads

Scalar payloads are supported for bridge cases such as idempotency replay:

```php
return new JsonResponse('stored', 200);
```

Normal public API endpoints should still prefer explicit array/object/read-model payloads.

See also: [API](API), [ApiResponse](ApiResponse), [ApiErrorResponse](ApiErrorResponse), [TextResponse](TextResponse).
