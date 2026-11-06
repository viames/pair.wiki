# Pair framework: JsonResponse

`Pair\Http\JsonResponse` is the explicit JSON response object for Pair v4 controllers.

Use it when an action should return a `ResponseInterface` instead of sending JSON immediately through legacy helpers.

## Constructor

### `new JsonResponse(mixed $payload, int $httpCode = 200, array $headers = [], ?bool $head = null, int $jsonFlags = 0)`

Arguments:

* `payload`: JSON payload to emit. Arrays, objects, read models, scalar values, and `null` are accepted.
* `httpCode`: HTTP status code.
* `headers`: optional additional headers keyed by header name.

Example:

```php
use Pair\Http\JsonResponse;

return new JsonResponse(['saved' => true], 201);
```

With explicit cache headers:

```php
return new JsonResponse(['id' => 7], 200, [
	'ETag' => '"abc123"',
	'Cache-Control' => 'public, max-age=300',
]);
```

Read-model payloads are converted to arrays before JSON encoding.

Read-model example (the version belongs to the application):

```php
use Pair\Data\ArraySerializableData;
use Pair\Data\ReadModel;
use Pair\Http\JsonResponse;

/**
 * Public health payload for an API endpoint.
 */
final readonly class HealthReadModel implements ReadModel {

	use ArraySerializableData;

	/**
	 * Build the health payload.
	 */
	public function __construct(
		public bool $ok,
		public string $version
	) {}

	/**
	 * Export the public health payload.
	 *
	 * @return	array<string, mixed>
	 */
	public function toArray(): array {

		return [
			'ok' => $this->ok,
			'version' => $this->version,
		];

	}

}

return new JsonResponse(new HealthReadModel(true, '1.0.0'), 200);
```

## Behavior

* `send()` emits `Content-Type: application/json` and then any additional headers. Passing a `Content-Type` header replaces the default, which is how Problem Details responses use `application/problem+json`.
* The explicit status is preserved for every payload, including `[]`, `false`, `0` and `null`. No automatic promotion to `204` occurs.
* HEAD and statuses 1xx, 204, 205 and 304 never emit a body. `head=null` detects the exact `HEAD` request method; an explicit boolean overrides it.
* JSON encoding uses `JSON_THROW_ON_ERROR` before headers are emitted. `jsonFlags` adds optional encoder flags.
* Compatibility note: this fixes the previous invalid behavior that promoted empty values to 204 and still printed a body. Callers needing no content must explicitly request 204 or use `EmptyResponse`.
* `send()` does not terminate execution by itself; the v4 dispatcher sends the response and then finishes the request.
* When `APP_DEBUG=true` and observability debug headers are enabled, `send()` also emits Pair correlation and trace timing headers.
* Legacy `ApiResponse::respond()`, `error()`, `success()`, and `paginated()` still terminate after sending to preserve their old contract.

## Standard envelopes

For Pair v4 web controllers, prefer the helper methods on [`Pair\Web\Controller`](Controller) when the endpoint should follow the shared JSON conventions:

```php
return $this->dataResponse([
	'updatedRows' => 12,
], 'Operation completed.');
```

This emits successful responses with domain data under `data` and non-domain metadata under `meta`:

```json
{
	"data": {
		"updatedRows": 12
	},
	"meta": {
		"message": "Operation completed."
	}
}
```

For HTTP errors, use Problem Details:

```php
return $this->problemResponse(
	'urn:pair:problem:invalid-request',
	'Invalid request',
	422,
	'The submitted request is missing a required field.',
	'INVALID_REQUEST'
);
```

This returns `application/problem+json` with the RFC 9457 base members plus optional Pair extension members such as `code` or `errors`.

## Scalar Payloads

Scalar payloads are supported for bridge cases such as idempotency replay:

```php
return new JsonResponse('stored', 200);
```

Normal public API endpoints should still prefer explicit array/object/read-model payloads.

See also: [API](API), [ApiResponse](ApiResponse), [ApiErrorResponse](ApiErrorResponse), [ReadModel](ReadModel), [ResponseInterface](ResponseInterface), [HttpCache](HttpCache), [Observability](Observability), [EmptyResponse](EmptyResponse), [TextResponse](TextResponse).
