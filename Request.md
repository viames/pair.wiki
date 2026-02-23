# Pair framework: Request

`Pair\Api\Request` is a small HTTP wrapper used by Pair API controllers.

It handles:

* method and headers
* JSON body parsing
* query parameter access
* basic validation rules
* helper extraction for Bearer and idempotency keys

## Core accessors

### `method(): string`

```php
$method = $this->request->method(); // GET, POST, PUT...
```

### `header(string $name): ?string`

```php
$auth = $this->request->header('Authorization');
$contentType = $this->request->header('Content-Type');
```

### `rawBody(): string`

Returns `php://input` (lazy-loaded and cached).

### `json(?string $key = null, mixed $default = null): mixed`

```php
$body = $this->request->json();
$email = $this->request->json('email');
```

### `query(?string $key = null, mixed $default = null): mixed`

```php
$page = $this->request->query('page', 1);
$allQuery = $this->request->query();
```

### `all(): array`

Merges `$_GET` + JSON body (JSON wins on key collisions).

## Auth and idempotency helpers

### `bearerToken(): ?string`

Extracts token from `Authorization: Bearer ...`.

### `idempotencyKey(): ?string`

Supports both:

* `Idempotency-Key`
* `X-Idempotency-Key`

### `isReplayRequest(): bool`

True when `X-Pair-Replay` header is `1` or `true`.

## Validation

### `validate(array $rules): array`

Supported rule names:

* `required`
* `string`
* `int`
* `numeric`
* `email`
* `bool`
* `min:N`
* `max:N`

Example:

```php
$data = $this->request->validate([
    'email' => 'required|email',
    'age' => 'int|min:18',
    'name' => 'required|string|max:120'
]);
```

On validation error, Pair sends `INVALID_FIELDS` via `ApiResponse::error(...)`.

### `requireFields(array $fields): array`

Shortcut for required-only checks.

```php
$data = $this->request->requireFields(['email', 'password']);
```

## Content-type and client info

### `isJson(): bool`

Checks if content-type includes `application/json`.

### `ip(): string`

Returns client IP using `REMOTE_ADDR`.

## Frequent usage recipes

### Validate optional and required fields

```php
$data = $this->request->validate([
    'email' => 'required|email|max:120',
    'age' => 'int|min:18',
    'newsletter' => 'bool',
]);
```

### Merge GET + JSON payload

```php
// GET /api/users?page=2 with JSON body {"status":"active"}
$all = $this->request->all();
// ['page' => '2', 'status' => 'active']
```

### Bearer + idempotency extraction

```php
$token = $this->request->bearerToken();
$key = $this->request->idempotencyKey();

if (!$token) {
    \Pair\Api\ApiResponse::error('AUTH_TOKEN_MISSING');
}
```

### Replay-aware handling

```php
if ($this->request->isReplayRequest()) {
    // optional relaxed branch for offline queue retries
}
```

## Validation behavior notes

* `validate()` returns only validated keys.
* For non-required fields, missing values are skipped.
* On error, response is sent immediately through `ApiResponse::error('INVALID_FIELDS', ...)`.

## Common pitfalls

* Assuming JSON body is always present on POST/PUT.
* Forgetting that `all()` lets JSON override same-named query keys.
* Treating `int` rule output as already casted integer (cast explicitly if needed).

See also: [API](API), [ApiResponse](ApiResponse), [Idempotency](Idempotency).
