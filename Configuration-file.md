# Pair framework: `.env` configuration

Pair reads runtime configuration from `APPLICATION_PATH/.env` through `Pair\Core\Env`.

If the file does not exist, Pair loads internal defaults and can still boot.

## Example `.env`

```ini
# Application
APP_NAME=My Pair App
APP_VERSION=1.0.0
APP_ENV=development
APP_DEBUG=true

# Time zone handling
UTC_DATE=true

# Database
DB_HOST=localhost
DB_NAME=app_db
DB_USER=root
DB_PASS=secret
DB_UTF8=true

# Pair behavior
PAIR_AUDIT_ALL=true
PAIR_SINGLE_SESSION=true
PAIR_AUTH_BY_EMAIL=true

# Logging integrations (optional)
PAIR_LOGGER_EMAIL_RECIPIENTS=
PAIR_LOGGER_EMAIL_THRESHOLD=
PAIR_LOGGER_TELEGRAM_CHAT_IDS=
PAIR_LOGGER_TELEGRAM_THRESHOLD=

# Security / crypt keys (optional but recommended)
OPTIONS_CRYPT_KEY=
AES_CRYPT_KEY=

# OAuth2 (optional)
OAUTH2_TOKEN_LIFETIME=3600

# Third-party services (optional)
SENTRY_DSN=
INSIGHT_HUB_API_KEY=
INSIGHT_HUB_PERFORMANCE=false
MYSQLDUMP_PATH=
```

## Environment variants example

### Local development

```ini
APP_ENV=development
APP_DEBUG=true
UTC_DATE=true
DB_UTF8=true
```

### Production

```ini
APP_ENV=production
APP_DEBUG=false
UTC_DATE=true
DB_UTF8=true
PAIR_LOGGER_EMAIL_RECIPIENTS=alerts@example.com
PAIR_LOGGER_EMAIL_THRESHOLD=error
```

## Real default values used by `Env`

When `.env` is missing, `Pair\Core\Env::DEFAULTS` is used:

* `APP_NAME=Pair Application`
* `APP_VERSION=1.0`
* `APP_ENV=production`
* `APP_DEBUG=false`
* `DB_UTF8=true`
* `OAUTH2_TOKEN_LIFETIME` from `OAuth2Token::LIFETIME`
* `PAIR_SINGLE_SESSION=true`
* `PAIR_AUDIT_ALL=true`
* `PAIR_AUTH_BY_EMAIL=true`
* `UTC_DATE=true`

## Type casting rules

`Env::load()` automatically casts unquoted values:

* `true` / `false` -> boolean
* `123` -> integer
* `12.5` -> float
* everything else -> string

Quoted values remain strings:

```ini
APP_DEBUG="false"   # string, not boolean
```

## Key options

### `UTC_DATE`

If `true`, Pair forces PHP timezone to UTC (`BASE_TIMEZONE=UTC`) and handles date conversion around UTC-oriented persistence.

If `false`, Pair keeps PHP default timezone behavior.

If your server does not define a default timezone and you set `UTC_DATE=false`, define it explicitly in bootstrap:

```php
date_default_timezone_set('Europe/Rome');
```

### `DB_UTF8`

If enabled, Pair applies UTF-8/utf8mb4 settings on DB connection startup (`Database::setUtf8unicode()`).

This is useful to avoid charset/collation mismatches and emoji issues.

### `APP_ENV`

Used by `Application::getEnvironment()`:

* `development`
* `staging`
* `production` (default)

### `PAIR_SINGLE_SESSION`

Controls whether multiple concurrent sessions for the same user are allowed.

## Best practices

* Keep secrets in `.env`, not in Git.
* Use different `.env` files per environment (local/staging/production).
* Prefer booleans/numbers without quotes when you want typed values.
* Keep `DB_UTF8=true` unless you have a very specific legacy constraint.
* Keep VAPID private key and API secrets out of frontend-exposed code.

See also: [Env](Env), [Application](Application), [index.php](index).
