# Pair framework: enable mobile auth in an app

This guide shows how a Pair v4 application can enable the built-in mobile authentication contract used by `PairMobileKit` and `PairMobileAndroid`.

## 1. Apply the token migration

Apply the Pair token migrations through the application migration runner. The Pair starter uses `php migrate-cli.php`. [Migration files and order](https://github.com/viames/pair/blob/main/docs/MOBILE_AUTH_APP_SETUP.md#1-apply-the-token-migration).

## 2. Configure token lifetimes

Default access tokens last 900 seconds and refresh tokens last 2,592,000 seconds. [Configuration and fallback behavior](https://github.com/viames/pair/blob/main/docs/MOBILE_AUTH_APP_SETUP.md#2-configure-token-lifetimes).

## 3. Expose the standard API module

The standard API controller exposes login, registration, refresh, session validation and logout under `/api/auth`. It also provides native passkey endpoints. [Route list and versioned prefixes](https://github.com/viames/pair/blob/main/docs/MOBILE_AUTH_APP_SETUP.md#3-expose-the-standard-api-module).

## 4. Override registration and payload hooks

Customize the user snapshot and optional context in the application API controller. Signup requires an application implementation. [Hooks and examples](https://github.com/viames/pair/blob/main/docs/MOBILE_AUTH_APP_SETUP.md#4-override-registration-and-payload-hooks).

## 5. Publish the OpenAPI contract

Call [`SpecGenerator::addMobileAuthPaths()`](SpecGenerator) with the prefix used by the application. [OpenAPI example](https://github.com/viames/pair/blob/main/docs/MOBILE_AUTH_APP_SETUP.md#5-publish-the-openapi-contract).

## 6. Wire the native client

Use the shared JSON and Bearer contract from [the mobile auth guide](https://github.com/viames/pair/blob/main/docs/MOBILE_AUTH_APP_SETUP.md#6-wire-the-native-client), then wire [iOS](Mobile-iOS-stack) or [Android](Mobile-Android-stack).

## 7. Administrative revocation

Use the [ApiToken](ApiToken) methods inside an app-owned, permission-checked endpoint. [Revocation scope and safe response fields](https://github.com/viames/pair/blob/main/docs/MOBILE_AUTH_APP_SETUP.md#7-administrative-revocation).

## 8. Enable native passkeys

Apply the user-passkey migration and configure the relying party and allowed origins. Verify the signed app association for each platform. [Configuration and verification](https://github.com/viames/pair/blob/main/docs/MOBILE_AUTH_APP_SETUP.md#8-enable-native-passkeys).

See also [ApiController](ApiController), [ApiToken](ApiToken) and [API](API).
