# Pair framework: PasskeyController

`Pair\Api\PasskeyController` is an API base controller that exposes ready-to-use Passkey/WebAuthn endpoints.

It extends `CrudController`, so you can use passkey endpoints and CRUD resources in the same API module.

## Quick usage

```php
<?php

namespace App\Modules\Api;

class ApiController extends \Pair\Api\PasskeyController {}
```

## Built-in endpoints

* `POST /api/passkey/login/options`
* `POST /api/passkey/login/verify`
* `POST /api/passkey/register/options` (requires auth session)
* `POST /api/passkey/register/verify` (requires auth session)
* `GET /api/passkey/list` (requires auth session)
* `DELETE /api/passkey/revoke/{id}` (requires auth session)

## Behavior notes

* Login flows can be usernameless or can receive `username` in payload.
* Registration and management endpoints call `requireAuth()`.
* Challenge creation/verification is delegated to `Pair\Services\PasskeyAuth`.
* `passkeyAction()` routes by URL params and HTTP method; unknown combinations return `NOT_FOUND`.

## Payload shapes

### Login options request

```json
{ "username": "john" }
```

`username` is optional.

### Login verify request

```json
{
  "credential": { "...": "serialized WebAuthn assertion" },
  "username": "john",
  "timezone": "Europe/Rome"
}
```

`username` and `timezone` are optional (`timezone` defaults to UTC if invalid/missing).

### Register options request

```json
{ "displayName": "John Doe" }
```

`displayName` is optional.

### Register verify request

```json
{
  "credential": { "...": "serialized WebAuthn attestation" },
  "label": "My MacBook"
}
```

`label` is optional.

## Typical responses

* Login verify success:
  * `message`, `userId`, `sessionId`
* Register verify success (`201`):
  * `message`, `passkey` object (`id`, `label`, `credentialId`, `createdAt`)
* Revoke success:
  * HTTP `204 No Content`

See also: [API](API), [ApiController](ApiController), [CrudController](CrudController), [PasskeyAuth](PasskeyAuth), [UserPasskey](UserPasskey), [PairPasskey.js](PairPasskey.js).
