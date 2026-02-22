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

See also: [API](API), [ApiResponse](ApiResponse), [Idempotency](Idempotency).
