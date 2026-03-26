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
TELEGRAM_API_BASE_URL="https://api.telegram.org"
TELEGRAM_TIMEOUT=20
TELEGRAM_CONNECT_TIMEOUT=5
TELEGRAM_WEBHOOK_SECRET_TOKEN=

# passkey / webauthn
PASSKEY_RP_ID=
PASSKEY_RP_NAME=
PASSKEY_ALLOWED_ORIGINS=
PASSKEY_REQUIRE_USER_VERIFICATION=true

# google maps
GOOGLE_MAPS_API_KEY=
GOOGLE_MAPS_BROWSER_API_KEY=
GOOGLE_MAPS_TIMEOUT=15
GOOGLE_MAPS_CONNECT_TIMEOUT=5

# whatsapp cloud api
WHATSAPP_CLOUD_ACCESS_TOKEN=
WHATSAPP_CLOUD_PHONE_NUMBER_ID=
WHATSAPP_CLOUD_API_VERSION=v23.0
WHATSAPP_CLOUD_API_BASE_URL="https://graph.facebook.com"
WHATSAPP_CLOUD_TIMEOUT=20
WHATSAPP_CLOUD_CONNECT_TIMEOUT=5
WHATSAPP_CLOUD_WEBHOOK_VERIFY_TOKEN=
WHATSAPP_CLOUD_APP_SECRET=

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
* `TELEGRAM_API_BASE_URL`
* `TELEGRAM_TIMEOUT`
* `TELEGRAM_CONNECT_TIMEOUT`
* `TELEGRAM_WEBHOOK_SECRET_TOKEN`

Notes:

* `PAIR_LOGGER_TELEGRAM_CHAT_IDS` accepts standard Telegram numeric chat IDs, including negative IDs for groups and channels
* `TELEGRAM_API_BASE_URL` can target the official cloud endpoint or a local Bot API server
* `TELEGRAM_WEBHOOK_SECRET_TOKEN` is the shared secret Telegram sends in `X-Telegram-Bot-Api-Secret-Token`

### Passkey / WebAuthn

* `PASSKEY_RP_ID`
* `PASSKEY_RP_NAME`
* `PASSKEY_ALLOWED_ORIGINS`
* `PASSKEY_REQUIRE_USER_VERIFICATION`

### Google Maps

* `GOOGLE_MAPS_API_KEY`
* `GOOGLE_MAPS_BROWSER_API_KEY`
* `GOOGLE_MAPS_TIMEOUT`
* `GOOGLE_MAPS_CONNECT_TIMEOUT`

### WhatsApp Cloud API

* `WHATSAPP_CLOUD_ACCESS_TOKEN`
* `WHATSAPP_CLOUD_PHONE_NUMBER_ID`
* `WHATSAPP_CLOUD_API_VERSION`
* `WHATSAPP_CLOUD_API_BASE_URL`
* `WHATSAPP_CLOUD_TIMEOUT`
* `WHATSAPP_CLOUD_CONNECT_TIMEOUT`
* `WHATSAPP_CLOUD_WEBHOOK_VERIFY_TOKEN`
* `WHATSAPP_CLOUD_APP_SECRET`

Notes:

* `WHATSAPP_CLOUD_ACCESS_TOKEN` should be a long-lived or system user token with `whatsapp_business_messaging`
* `WHATSAPP_CLOUD_PHONE_NUMBER_ID` is the business phone number ID used by the `/messages` and `/media` endpoints
* `WHATSAPP_CLOUD_WEBHOOK_VERIFY_TOKEN` is your own shared secret for the `hub.*` verification challenge
* `WHATSAPP_CLOUD_APP_SECRET` lets Pair verify `X-Hub-Signature-256` on inbound webhooks

### Web Push (VAPID)

* `PUSH_VAPID_PUBLIC`
* `PUSH_VAPID_PRIVATE`
* `PUSH_VAPID_SUBJECT`

## Notes

* Keep secrets in `.env`, not in Git.
* Keep numeric/boolean values unquoted if you want automatic type casting.
* Keep `APP_ENV` aligned with your deployment target (development/staging/production).
* Use environment-specific `.env` values for local/staging/production.
* Keep `GOOGLE_MAPS_API_KEY` server-side only and use a browser-restricted key for `GOOGLE_MAPS_BROWSER_API_KEY`.
* Keep `WHATSAPP_CLOUD_ACCESS_TOKEN` and `WHATSAPP_CLOUD_APP_SECRET` server-side only.
* Tune API limits by traffic class and verify `429` handling in clients.

See also: [Env](Env), [API](API), [RateLimiter](RateLimiter), [ThrottleMiddleware](ThrottleMiddleware), [Request](Request).
