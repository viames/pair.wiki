# Pair framework: ApiResponse

`Pair\Api\ApiResponse` standardizes JSON responses for API endpoints.

It provides:

* built-in error registry (`ApiResponse::ERRORS`)
* runtime custom error registration
* helper methods for success/error/paginated payloads

## Main methods

### `ApiResponse::respond(array|stdClass|null $data, int $httpCode = 200): void`

Returns a JSON response with custom status code.

```php
use Pair\Api\ApiResponse;

ApiResponse::respond(['saved' => true], 201);
```

### `ApiResponse::success(?string $message = null): void`

Shortcut for successful response.

```php
ApiResponse::success('Done');
```

### `ApiResponse::error(string $errorCode, array $extra = []): void`

Returns standardized JSON error.  
If error code is unknown, Pair falls back to `INTERNAL_SERVER_ERROR`.

```php
ApiResponse::error('BAD_REQUEST', ['detail' => 'Missing field']);
```

### `ApiResponse::paginated(array $data, int $page, int $perPage, int $total): void`

Returns:

* `data`
* `meta.page`
* `meta.perPage`
* `meta.total`
* `meta.lastPage`

```php
ApiResponse::paginated($rows, 2, 20, 95);
```

## Custom application errors

Register app-specific error codes:

```php
ApiResponse::registerErrors([
    'PROFILE_NOT_COMPLETE' => [
        'httpCode' => 409,
        'message' => 'User profile is incomplete'
    ]
]);
```

Then:

```php
ApiResponse::error('PROFILE_NOT_COMPLETE');
```

## Notes

* Custom errors override built-in ones if keys collide.
* Extra payload keys are sanitized to string keys only.
* The actual output uses `Utilities::jsonResponse()` / `Utilities::jsonError()`.

See also: [API](API), [Request](Request), [Idempotency](Idempotency).
