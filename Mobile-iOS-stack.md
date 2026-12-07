# Pair Mobile iOS Stack

This page documents the reusable native iOS stack for apps that talk to Pair APIs. Its goal is to avoid rebuilding login, session handling, networking, and image caching differently in every project.

The Android counterpart is [Mobile Android stack](Mobile-Android-stack).

The [versioned iOS guide](https://github.com/viames/pair/blob/main/docs/MOBILE_IOS_STACK.md) is maintained with the library source.

## Boundaries

Pair provides:

* stable API contracts for login, registration, `/auth/me`, and logout
* built-in Pair v4 mobile auth endpoints in `Pair\Api\ApiController`
* short-lived Bearer access tokens and optional persistent refresh tokens
* mobile `remember_me` enabled by default
* mobile sessions separated from cookies, PHP sessions, and web remember-me records
* the Swift package `PairMobileKit` in `mobile/ios/PairMobileKit`

Each app provides:

* domain-specific models, such as municipality, venue, customer, or tenant
* native routing and UI
* city, tenant, or default-context management
* application endpoints beyond authentication

## Swift package

The package is installable through Swift Package Manager from:

```text
mobile/ios/PairMobileKit
```

Main components:

* `PairURLSessionTransport`: `URLSession` with HTTP cache, conservative timeouts, and cookies disabled
* `PairAPIClient`: JSON client with Bearer auth, `data` envelopes, `401` invalidation, and compatibility with both nested and flat Pair error payloads
* `PairAuthService`: login and registration with `remember_me=true` forced and hidden from users
* `PairAuthSession` and `PairStoredAuthSession`: token metadata, user snapshot, expiration, and optional app context
* `PairAuthSessionManager`: Keychain-backed bootstrap, token refresh, and single-flight refresh coalescing
* `PairPasskeyAuthorizationCoordinator`: AuthenticationServices assertion and registration with relying-party validation and cancellation propagation
* `PairPasskeyService`: standard native passkey login, list, registration, and revocation endpoints
* `PairJSONValue`: nested JSON extra payloads without custom request types for small project fields
* `PairKeychainStore`: Codable Keychain store using an attribute that can migrate to a new phone
* `PairRemoteImageCache` and `PairCachedRemoteImage`: cookie-free memory and disk image cache

## Minimum API contract

Use the [shared mobile API setup](Mobile-auth-app-setup#3-expose-the-standard-api-module)
and the [request and response examples](https://github.com/viames/pair/blob/main/docs/MOBILE_AUTH_APP_SETUP.md#6-wire-the-native-client).

## Backend storage

Use the [token migration and configuration guide](Mobile-auth-app-setup#1-apply-the-token-migration)
for the storage and lifecycle of mobile sessions.

## Session and device transfer

Apps store the session snapshot in Keychain with `kSecAttrAccessibleAfterFirstUnlock`. The snapshot includes the access token, optional refresh token, access-token expiration, user snapshot, and optional app context. This allows the token state to be included in backup and device-transfer flows supported by the system.

Startup must run through `PairAuthSessionManager.bootstrap(validate:refresh:)` before showing internal screens:

* if there is no snapshot, the result is `.missing`
* if the access token is valid, the manager validates the session
* if the access token is expired or inside the refresh leeway, the manager refreshes it first
* if validation succeeds, the result is `.valid`
* if validation or refresh fails because the network is unavailable, the result is `.offline` and the saved snapshot is preserved
* if validation or refresh fails with a definitive auth error, the result is `.invalidated` and Keychain is cleared

Before authenticated API calls, use `validAccessToken(refresh:)`. Concurrent callers share a single refresh task, so rotated refresh tokens do not race each other.

## Separation from web login

Native apps must not use Pair cookies, `sid`, `PHPSESSID`, or `user_remembers` records. Mobile uses only Bearer tokens in `api_tokens`.

App login must not close or renew web login. Web login must not revoke mobile tokens except for account deactivation or explicit revocation.

## Native passkeys

Create `PairPasskeyAuthorizationCoordinator` with the same API base URL used by `PairAPIClient`, then pass it to `PairPasskeyService`. Login produces the normal `PairAuthSession`; account management uses the Bearer token already held by the API client.

```swift
let coordinator = PairPasskeyAuthorizationCoordinator(
	apiBaseURL: URL(string: "https://example.test/api/v1")!
)
let passkeys = PairPasskeyService<AppUser>(client: client, coordinator: coordinator)

let session = try await passkeys.login(deviceName: "iPhone")
let registered = try await passkeys.register(displayName: session.user.name, label: "iPhone")
let activePasskeys = try await passkeys.passkeys()
try await passkeys.revoke(id: registered.id)
```

The app target must declare `webcredentials:example.test` in Associated Domains. The relying-party domain must serve an `apple-app-site-association` file that authorizes the app identifier. Pair validates that the server-provided RP ID owns the configured API host before showing the system sheet.

## iOS example

Follow the [complete integration example](https://github.com/viames/pair/blob/main/docs/MOBILE_IOS_STACK.md#ios-example) for client setup and
session handling. See the [package README](https://github.com/viames/pair/tree/main/mobile/ios/PairMobileKit)
for the library's quick start.

## Adoption rules

1. Use `PairURLSessionTransport` or an equivalent cookie-free transport.
2. Do not expose a `remember me` toggle in native apps.
3. Store the auth snapshot only in Keychain.
4. Gate internal screens behind `PairAuthSessionManager.bootstrap(validate:refresh:)`.
5. Use `validAccessToken(refresh:)` before authenticated API calls.
6. Clear Keychain on logout, account deactivation, or definitive auth failure.
7. Preserve Keychain snapshots for network and offline errors.
8. Keep application models out of `PairMobileKit`.

## Required checks

Every mobile stack change must pass:

```sh
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer swift test --package-path mobile/ios/PairMobileKit
```

Pair CI runs this command on macOS, separately from the PHP matrix on Ubuntu.

See also: [Mobile Android stack](Mobile-Android-stack), [API](API), [ApiController](ApiController), [ApiToken](ApiToken), [User](User), [UserRemember](UserRemember), [Upgrade-to-v4](Upgrade-to-v4).
