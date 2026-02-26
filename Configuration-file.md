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
UTC_DATE=true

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

# third-party optional services
INSIGHT_HUB_API_KEY=
INSIGHT_HUB_PERFORMANCE=false
AIRCALL_API_ID=
AIRCALL_API_TOKEN=
AIRCALL_API_HOST=
AIRCALL_BASE_URL=
AIRCALL_CONNECT_TIMEOUT=5
AIRCALL_TIMEOUT=20
AIRCALL_MAX_RETRIES=1
AIRCALL_RETRY_DELAY_MS=300
ONE_SIGNAL_APP_ID=
ONE_SIGNAL_REST_API_KEY=
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
STRIPE_API_VERSION=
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
* `UTC_DATE`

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

### Third-party services

* `INSIGHT_HUB_API_KEY`
* `INSIGHT_HUB_PERFORMANCE`
* `AIRCALL_API_ID`
* `AIRCALL_API_TOKEN`
* `AIRCALL_API_HOST`
* `AIRCALL_BASE_URL`
* `AIRCALL_CONNECT_TIMEOUT`
* `AIRCALL_TIMEOUT`
* `AIRCALL_MAX_RETRIES`
* `AIRCALL_RETRY_DELAY_MS`
* `ONE_SIGNAL_APP_ID`
* `ONE_SIGNAL_REST_API_KEY`
* `STRIPE_SECRET_KEY`
* `STRIPE_WEBHOOK_SECRET`
* `STRIPE_API_VERSION`

## Notes

* Keep secrets in `.env`, not in Git.
* Keep numeric/boolean values unquoted if you want automatic type casting.
* Keep `APP_ENV` aligned with your deployment target (development/staging/production).
* Use environment-specific `.env` values for local/staging/production.

See also: [Env](Env), [Application](Application), [index.php](index), [AircallAPI](AircallAPI), [PWA](PWA), [PairPasskey.js](PairPasskey.js).
