# Pair framework: Request

`Pair\Api\Request` is the HTTP wrapper used by Pair API controllers.

It covers:

* method and header access
* lazy JSON body parsing
* query parameter access
* lightweight validation rules
* request-object mapping through `RequestData`
* bearer token, API session, and idempotency-key extraction
* trusted-proxy-aware client IP resolution

## Main methods (deep dive)

### 1) Basic accessors: `method()`, `header()`, `query()`, `all()`

Use these when the controller needs to inspect the request shape quickly.

```php
$method = $this->request->method(); // GET, POST, PUT...
$auth = $this->request->header('Authorization');
$contentType = $this->request->header('Content-Type');
$page = $this->request->query('page', 1);
$allQuery = $this->request->query();
```

`all()` merges `$_GET` and the parsed JSON body. JSON values take precedence for matching keys, including numeric keys. The merge preserves the original keys.

```php
// GET /api/users?page=2 with JSON body {"status":"active"}
$all = $this->request->all();
// ['page' => '2', 'status' => 'active']
```

### 2) Body helpers: `rawBody()`, `json()`, `isJson()`

`rawBody()` reads `php://input` lazily and caches it. It preserves a literal `0`. The parsed `json()` helper still returns its default for scalar input.

`json()` parses the request body as JSON and returns either the whole associative array or a single key:

```php
$body = $this->request->json();
$email = $this->request->json('email');
```

`isJson()` checks whether the content type includes `application/json`.

```php
if (!$this->request->isJson()) {
    return \Pair\Api\ApiResponse::errorResponse('UNSUPPORTED_MEDIA_TYPE', [
        'expected' => 'application/json',
    ]);
}
```

Practical note: the current implementation expects the decoded JSON body to be an array. Invalid JSON, empty bodies, or scalar JSON payloads effectively behave like `null`.

### 3) Validation: `validateOrResponse()`, `validateObjectOrResponse()`, `validate()`, and `requireFields()`

Supported rules:

* `required`
* `string`
* `int`
* `numeric`
* `email`
* `bool`
* `min:N`
* `max:N`

For explicit v4 actions, use `validateOrResponse()` and return an error response to the dispatcher:

```php
$result = $this->request->validateOrResponse([
    'email' => 'required|email|max:120',
    'age' => 'int|min:18',
    'newsletter' => 'bool',
]);

if ($result instanceof \Pair\Api\ApiErrorResponse) {
    return $result;
}

$data = $result;
```

Current behavior:

* `validateOrResponse()` returns only validated keys or an explicit `ApiErrorResponse`
* `validateObjectOrResponse()` returns a `RequestData` object or an explicit `ApiErrorResponse`
* `validate()` remains the legacy bridge and still responds immediately with `INVALID_FIELDS`
* missing optional fields are skipped
* validated arrays are **not** cast automatically

That last point matters:

* `int` accepts digit strings, but you should still cast to `(int)` yourself
* `bool` accepts `true`, `false`, `1`, `0`, `'1'`, `'0'`, `'true'`, `'false'`, but it does not cast the result to a PHP boolean for you
* decimal `min:N` and `max:N` bounds are compared numerically when both the value and the rule parameter are numeric
* numeric-looking strings use numeric bounds even with a `string` rule; `string|max:3` is not a length check for a value such as `'1000'`
* optional `null` values are skipped as well as missing keys, so the validated result does not preserve the distinction between omission and an explicit JSON `null`
* `required` rejects `null` and `''`; combine it with a type rule when the field must have a particular shape
* unknown rule names are currently ignored; use only the supported rules listed above and keep domain checks explicit

For example, map an accepted boolean without using `(bool)` on a string:

```php
if (array_key_exists('newsletter', $data)) {
	$newsletter = in_array($data['newsletter'], [true, 1, '1', 'true'], true);
}
```

The PHP cast `(bool)'false'` is `true`, even though the request validator accepts `'false'` as a boolean representation. Put this conversion in a request object's mapper when it is reused.

Legacy terminate-on-error variant:

```php
$data = $this->request->validate([
	'email' => 'required|email|max:120',
	'age' => 'int|min:18',
]);
```

Required-only shortcut:

```php
$data = $this->request->requireFields(['email', 'password']);
```

### 3.1) Mapping to request objects

For custom endpoints, prefer a small `RequestData` object when the action needs typed, normalized input.

```php
$payload = $this->request->validateObjectOrResponse(\App\Api\Requests\CreateOrderRequest::class, [
    'customerId' => 'required|int',
    'amount' => 'required|numeric|min:0.01',
    'currency' => 'required|string|max:3',
]);

if ($payload instanceof \Pair\Api\ApiErrorResponse) {
    return $payload;
}

// $payload is now a CreateOrderRequest instance.
```

### 4) Auth and delivery helpers: `bearerToken()`, `sessionIdentifier()`, `idempotencyKey()`, `isReplayRequest()`

`bearerToken()` extracts `Authorization: Bearer ...` when present. The scheme is parsed case-insensitively and uses the same Authorization fallback keys as the OAuth bootstrap code.

`sessionIdentifier()` returns the legacy `sid` query parameter when present, otherwise it reads the `X-Pair-Session` header. New clients should prefer `X-Pair-Session` when they still need session-based API calls, because it avoids putting session IDs in URLs.

Authorization parsing is delegated to [AuthorizationHeader](AuthorizationHeader), so API request code and OAuth bootstrap code share the same Basic and Bearer parsing behavior.

`idempotencyKey()` supports both:

* `Idempotency-Key`
* `X-Idempotency-Key`

`isReplayRequest()` returns `true` when `X-Pair-Replay` is `1` or `true`.

```php
$token = $this->request->bearerToken();
$sessionId = $this->request->sessionIdentifier();
$key = $this->request->idempotencyKey();

if (!$token) {
    return \Pair\Api\ApiResponse::errorResponse('AUTH_TOKEN_MISSING');
}
```

Replay-aware example:

```php
if ($this->request->isReplayRequest()) {
    // optional branch for offline queue or retried mobile requests
}
```

### 5) `ip(): string`

`ip()` returns the effective client IP.

Current behavior:

* uses `REMOTE_ADDR` by default
* trusts `Forwarded` and `X-Forwarded-For` only when `REMOTE_ADDR` belongs to `PAIR_TRUSTED_PROXIES`
* supports exact proxy IPs and CIDR ranges in `PAIR_TRUSTED_PROXIES`
* prefers the standardized `Forwarded` header when available

Example `.env`:

```ini
PAIR_TRUSTED_PROXIES=127.0.0.1,10.0.0.0/8,192.168.0.0/16
```

Example:

```php
$ip = $this->request->ip();
$limiterKey = 'throttle:login:' . $ip;
```

## Secondary behavior

* `rawBody()` and `json()` are lazy and cached.
* `header()` handles special server variables such as `Content-Type` and `Content-Length`.
* `all()` is convenient, but remember that JSON overrides same-named query parameters.

## Common pitfalls

* Assuming JSON is always present on `POST`, `PUT`, or `PATCH`.
* Forgetting that `all()` lets JSON override same-named query keys.
* Treating array validation as automatic type casting.
* Putting endpoint normalization in comments instead of in a `RequestData::fromArray()` implementation.
* Trusting forwarded headers without configuring `PAIR_TRUSTED_PROXIES`.

See also: [API](API), [RequestData](RequestData), [AuthorizationHeader](AuthorizationHeader), [ApiResponse](ApiResponse), [Idempotency](Idempotency), [ThrottleMiddleware](ThrottleMiddleware).

## HTTP syntax corrections

`method()` preserves the case-sensitive HTTP method token. `isJson()` uses the parsed media type, accepts case-insensitive type/subtype and parameters, and does not accept substring matches such as `notapplication/json`. Use [MediaType](MediaType) for explicit negotiation. Legacy `all()` still merges query and body; separate them for strict API contracts.
