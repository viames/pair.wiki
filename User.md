# Pair framework: User

`Pair\Models\User` is the core authentication/ACL model.

It handles login state, permissions, remember-me flow, session integration, and user profile information.

## Key methods

### Access control

* `canAccess(string $module, ?string $action = null): bool`

Checks ACL rules; super users bypass checks.

### Identity and profile

* `avatar(): string` (initials + computed background color)
* virtual properties via `__get`: `fullName`, `groupName`

### Auth/session-related hooks

The model exposes many overridable hooks for auth lifecycle:

* `beforeLogin()`, `afterLogin()`
* `afterLoginFailed()`
* `beforeLogout()`, `afterLogout()`
* remember-me hooks (`beforeRememberMeCreate`, `afterRememberMeCreate`, etc.)

## Implementation examples

ACL check:

```php
if (!$user->canAccess('orders', 'edit')) {
    throw new \Exception('Access denied');
}
```

Avatar rendering:

```php
echo $user->avatar();
```

## Notes

* The class integrates with `Session`, `Rule`, and `Audit` models.
* It supports email/username auth depending on app settings.

See also: [Session](Session), [Rule](Rule), [Locale](Locale), [UserRemember](UserRemember), [OAuth2Token](OAuth2Token).
