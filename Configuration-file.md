# Pair framework: `.env` configuration

Pair reads runtime configuration from `APPLICATION_PATH/.env` through `Pair\Core\Env`.

This page reflects `~/Sites/pair/.env.example`.

## Reference `.env` template

```ini
# core app
APP_NAME="Pair Application"
APP_VERSION="1.0"
APP_ENV=production
APP_DEBUG=false

# database
DB_HOST=127.0.0.1
DB_NAME=pair
DB_USER=root
DB_PASS=
DB_UTF8=true

# framework behavior
OAUTH2_TOKEN_LIFETIME=3600
PAIR_SINGLE_SESSION=true
PAIR_AUTH_BY_EMAIL=true
PAIR_AUDIT_ALL=true
PAIR_API_RATE_LIMIT_ENABLED=true
PAIR_API_RATE_LIMIT_MAX_ATTEMPTS=60
PAIR_API_RATE_LIMIT_DECAY_SECONDS=60
PAIR_API_RATE_LIMIT_REDIS_PREFIX="pair:rate_limit:"
PAIR_TRUSTED_PROXIES=
UTC_DATE=true

# redis (optional, used by API rate limiting; file fallback remains available)
REDIS_HOST=
REDIS_PORT=6379
REDIS_PASSWORD=
REDIS_DB=0
REDIS_TIMEOUT=1

# crypto
AES_CRYPT_KEY=
OPTIONS_CRYPT_KEY=

# logger and observability
PAIR_LOGGER_DISABLED=false
PAIR_LOGGER_EMAIL_RECIPIENTS=
PAIR_LOGGER_EMAIL_THRESHOLD=4
PAIR_LOGGER_TELEGRAM_CHAT_IDS=
PAIR_LOGGER_TELEGRAM_THRESHOLD=4
SENTRY_DSN=
TELEGRAM_BOT_TOKEN=

# passkey / webauthn
PASSKEY_RP_ID=
PASSKEY_RP_NAME=
PASSKEY_ALLOWED_ORIGINS=
PASSKEY_REQUIRE_USER_VERIFICATION=true

# web push (vapid)
PUSH_VAPID_PUBLIC=
PUSH_VAPID_PRIVATE=
PUSH_VAPID_SUBJECT=
```

## Key groups

### Core app

* `APP_NAME`
* `APP_VERSION`
* `APP_ENV`
* `APP_DEBUG`

### Database

* `DB_HOST`
* `DB_NAME`
* `DB_USER`
* `DB_PASS`
* `DB_UTF8`

### Framework behavior

* `OAUTH2_TOKEN_LIFETIME`
* `PAIR_SINGLE_SESSION`
* `PAIR_AUTH_BY_EMAIL`
* `PAIR_AUDIT_ALL`
* `PAIR_API_RATE_LIMIT_ENABLED`
* `PAIR_API_RATE_LIMIT_MAX_ATTEMPTS`
* `PAIR_API_RATE_LIMIT_DECAY_SECONDS`
* `PAIR_API_RATE_LIMIT_REDIS_PREFIX`
* `PAIR_TRUSTED_PROXIES`
* `UTC_DATE`

### Redis for API rate limiting

* `REDIS_HOST`
* `REDIS_PORT`
* `REDIS_PASSWORD`
* `REDIS_DB`
* `REDIS_TIMEOUT`

Notes:

* if `REDIS_HOST` is empty, Pair falls back to file-based rate limiting
* if Redis is temporarily unavailable, Pair falls back to file-based storage automatically
* `PAIR_TRUSTED_PROXIES` should contain exact IPs and/or CIDR ranges for trusted reverse proxies

Example:

```ini
PAIR_API_RATE_LIMIT_ENABLED=true
PAIR_API_RATE_LIMIT_MAX_ATTEMPTS=120
PAIR_API_RATE_LIMIT_DECAY_SECONDS=60
PAIR_API_RATE_LIMIT_REDIS_PREFIX="pair:rate_limit:"
PAIR_TRUSTED_PROXIES=127.0.0.1,10.0.0.0/8
REDIS_HOST=127.0.0.1
REDIS_PORT=6379
REDIS_PASSWORD=
REDIS_DB=0
REDIS_TIMEOUT=1
```

### Crypto

* `AES_CRYPT_KEY`
* `OPTIONS_CRYPT_KEY`

### Logger and observability

* `PAIR_LOGGER_DISABLED`
* `PAIR_LOGGER_EMAIL_RECIPIENTS`
* `PAIR_LOGGER_EMAIL_THRESHOLD`
* `PAIR_LOGGER_TELEGRAM_CHAT_IDS`
* `PAIR_LOGGER_TELEGRAM_THRESHOLD`
* `SENTRY_DSN`
* `TELEGRAM_BOT_TOKEN`

### Passkey / WebAuthn

* `PASSKEY_RP_ID`
* `PASSKEY_RP_NAME`
* `PASSKEY_ALLOWED_ORIGINS`
* `PASSKEY_REQUIRE_USER_VERIFICATION`

### Web Push (VAPID)

* `PUSH_VAPID_PUBLIC`
* `PUSH_VAPID_PRIVATE`
* `PUSH_VAPID_SUBJECT`

## Notes

* Keep secrets in `.env`, not in Git.
* Keep numeric/boolean values unquoted if you want automatic type casting.
* Keep `APP_ENV` aligned with your deployment target (development/staging/production).
* Use environment-specific `.env` values for local/staging/production.
* Tune API limits by traffic class and verify `429` handling in clients.

See also: [Env](Env), [API](API), [RateLimiter](RateLimiter), [ThrottleMiddleware](ThrottleMiddleware), [Request](Request).
