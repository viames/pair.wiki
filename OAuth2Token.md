# Pair framework: OAuth2Token

`Pair\Models\OAuth2Token` manages bearer token parsing and validation for OAuth2-like flows.

New endpoints use strict [AuthorizationHeader](AuthorizationHeader) and [OAuth2](OAuth2) parsers. The static `basicCredentials()` and `bearerToken()` facades preserve historical parsing only for frozen integrations. They do not implement the new strict OAuth profile.

## Constants

* `LIFETIME = 3600` (default seconds)

## Main methods

### Header parsing

* `basicCredentials(): ?array{id: string, secret: string}`
* `bearerToken(): ?string`

### Token generation/validation

* `generateToken(int $bytes = 256): string`
* `getLifetimeSeconds(): int` (uses `OAUTH2_TOKEN_LIFETIME` env override)
* `isValid(string $bearerToken): bool` — checks the enabled client, exact token bytes, and historical `updated_at` expiry.
* `validateBearer(string $bearerToken, ?int $lifetime = null, bool $fixedLifetime = true): ?string` — returns the enabled client ID; default expiry is based on `created_at`.
* `isLegacyValid(string $bearerToken): bool` — deprecated original SQL/refresh behavior for frozen consumers only.

### Standardized error replies

* `badRequest(string $detail): void` (400)
* `unauthorized(string $detail): void` (401 + `WWW-Authenticate: Bearer`)
* `forbidden(string $detail): void` (403)

These methods emit RFC 7807-like JSON problem details and terminate execution.

## Implementation examples

Extract bearer token:

```php
$token = \Pair\Models\OAuth2Token::bearerToken();

if (!$token || !\Pair\Models\OAuth2Token::isValid($token)) {
    \Pair\Models\OAuth2Token::unauthorized('Invalid or expired token');
}
```

Generate token value:

```php
$newToken = \Pair\Models\OAuth2Token::generateToken();
```

Basic client credentials:

```php
$creds = \Pair\Models\OAuth2Token::basicCredentials();
```

See also: [API](API), [Request](Request), [AuthorizationHeader](AuthorizationHeader), [User](User), [Session](Session).

Use `Pair\Api\OAuth2::clientCredentials()` to parse form-encoded client_secret_basic. Never log tokens or credentials. No schema migration is required by these corrections.
