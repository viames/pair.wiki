# Pair framework documentation

Pair is a compact PHP framework for server-rendered applications. It combines a classic MVC flow, an ActiveRecord-oriented ORM, API tooling, and lightweight frontend utilities without forcing a heavy build chain.

The current stable release is [Pair 4.5.1](https://github.com/viames/pair/releases/tag/4.5.1).
This wiki tracks Pair v4 on the default `main` branch; unreleased changes may appear before the next tag.
Pair v4 is the current stable line; the `v3` branch and `3.x` tags remain available for applications on the previous maintenance line.

The most useful way to read it is to distinguish between:

* class reference pages, which explain the main methods with examples and keep secondary methods concise
* workflow and integration pages, which focus on end-to-end patterns such as API modules, PWA features, or external service integrations

Pair 4.5.1 adds [lazy adapters](AdapterRegistry) and [service contracts](Integrations),
with expanded ORM regression coverage and [framework quality checks](https://github.com/viames/pair/blob/4.5.1/docs/QUALITY.md).
Review the [upgrade notes](Upgrade-to-v4#release-specific-changes) for changes you may observe in existing applications.

## Install and configure

Pair requires **PHP 8.4.1 or later within PHP 8**, with PHP 8.4 and 8.5 as the target runtimes, and the Composer extensions `curl`, `intl`, `json`, `mbstring`, `PDO`, and `pdo_mysql`. Optional features may require additional extensions or packages; check the relevant integration page before using them.

The default database driver requires MySQL 8.0 or later. Pair 4.1.12 adds
MySQL 26.10/`utf8mb4` coverage documented in [Database](Database#mysql-compatibility-and-unicode);
compare that page with the release installed in your application.

Install Pair 4.5.1 or a later compatible Pair 4 release:

```sh
composer require "viames/pair:^4.5.1"
```

For a ready-to-run application, use the [starter project](https://github.com/viames/pair_boilerplate).
Configure the environment and database before running the [bootstrap](index): see [Configuration file](Configuration-file), [htaccess](htaccess), and [Env](Env).

The stable starter 4.0.0 requires Pair ^4.1.12 and provides a single installation
command:

```sh
composer create-project viames/pair_boilerplate my-project
```

The fresh installer requires a new or empty database; existing application
databases are updated through migrations. The new app receives its own
`composer.lock`, which should be committed in the application's repository.

New modules should use `Pair\Web\Controller` and explicit responses. `Pair\Core\Controller`, [Model](Model), and [View](View) remain migration bridges; see [Upgrade to v4](Upgrade-to-v4).

Pair uses two distinct extension mechanisms:

* **Installable Packages**: ZIP/manifest packages for modules, templates, providers, or custom records; see [InstallablePackage](InstallablePackage) and [InstallablePackageRecord](InstallablePackageRecord).
* **Runtime Extensions**: explicit bootstrap registrations for adapters, services, UI renderers, routes, or configuration; see [RuntimeExtensionInterface](RuntimeExtensionInterface) and [AdapterRegistry](AdapterRegistry).

## Development and tests

Pair includes a PHPUnit suite, PHPStan analysis and repeatable benchmarks.

Typical local workflow:

* `composer install`
* `composer test`
* `composer analyse`
* `composer benchmark`

For real-server compatibility, run the separate `composer test:mysql` suite
after provisioning the isolated schema described in the
[MySQL integration guide](https://github.com/viames/pair/tree/main/tests/Integration/MySql).
CI targets PHP 8.4/8.5 and MySQL 8.0, 8.4 and 26.10. This suite does not use an
application's `.env` and does not replace application-specific verification.

Notes:

* the suite focuses on isolated framework behavior, so many tests do not require a full Pair application bootstrap
* `vendor/` is a local install artifact and should not be committed to the Pair repository
* when you change observable framework behavior, update the relevant wiki page together with the code

## Code generation

Pair v4 includes a small `bin/pair` generator for explicit web modules, API modules, and CRUD skeletons.
Start from [Generator](Generator) when creating new Pair v4 files.

## Recommended learning paths

### 1) Bootstrap and request lifecycle

Read [index.php](index) -> [Application](Application) -> [Router](Router) -> [Controller](Controller) -> [Input](Input) -> [UploadedFile](UploadedFile) -> [PageResponse](PageResponse) -> [FragmentResponse](FragmentResponse) -> [ResponseInterface](ResponseInterface).

### 2) Build a CRUD module with explicit responses

Read [Generator](Generator) -> [Controller](Controller) -> [PageResponse](PageResponse) -> [FragmentResponse](FragmentResponse) -> [ReadModel](ReadModel) -> [ActiveRecord](ActiveRecord) -> [Query](Query) -> [Form](Form).

### 3) Build a JSON API

Read [API](API) -> [ApiController](ApiController) -> [Request](Request) -> [RequestData](RequestData) -> [ApiResponse](ApiResponse) -> [JsonResponse](JsonResponse) -> [CrudController](CrudController) -> [ReadModel](ReadModel) -> [Idempotency](Idempotency).

### 4) Authentication, session, and ACL

Read [User](User) -> [Session](Session) -> [ApiToken](ApiToken) -> [AuthAttemptLimiter](AuthAttemptLimiter) -> [SocialAuth](SocialAuth) -> [Acl](Acl) -> [Rule](Rule) -> [OAuth2Token](OAuth2Token).

### 5) Native mobile API clients

Read [Mobile auth app setup](Mobile-auth-app-setup), [Mobile iOS stack](Mobile-iOS-stack), and [Mobile Android stack](Mobile-Android-stack) before wiring native apps directly to Pair authentication endpoints.

### 6) External services and integrations

Start from [Integrations](Integrations) for optional SDK requirements and adapter registration, then use the relevant service reference below.

### 7) Progressive enhancement

Start with [PairUI](PairUI.js), then add [scoped loading](PairUI.js#skeletons-for-an-area),
[PairMotion](PairMotion.js) or the [PWA helpers](PWA) when the application needs them.
Pair 4.4.8 also includes [PairNavigation](PairNavigation.js).

## Navigation tree

* Pair framework
* Core runtime and MVC -> [Application](Application), [Router](Router), [Controller](Controller), [Input](Input), [UploadedFile](UploadedFile), [FileMediaType](FileMediaType), [ResponseInterface](ResponseInterface), [PageResponse](PageResponse), [FragmentResponse](FragmentResponse), [JsonResponse](JsonResponse), [TextResponse](TextResponse), [EmptyResponse](EmptyResponse), [Model](Model), [View](View), [Generator](Generator)
* Forms and HTML layer -> [Form](Form), [FormControl](FormControl), [FormValidationPreset](FormValidationPreset), [File](File), [UiRenderer](UiRenderer), [UiTheme](UiTheme), [UiLogBarRenderer](UiLogBarRenderer), [TemplateRenderer](TemplateRenderer), [Classes folder](Classes-folder)
* Data and ORM -> [ReadModel](ReadModel), [MapsFromRecord](MapsFromRecord), [ArraySerializableData](ArraySerializableData), [RecordMapper](RecordMapper), [Payload](Payload), [ActiveRecord](ActiveRecord), [Query](Query), [Database](Database), [Collection](Collection), [JoinClause](JoinClause), [QueryGrammar](QueryGrammar)
* API stack -> [API](API), [ApiController](ApiController), [Request](Request), [RequestData](RequestData), [AuthorizationHeader](AuthorizationHeader), [ApiResponse](ApiResponse), [ApiErrorResponse](ApiErrorResponse), [ApiToken](ApiToken), [CrudController](CrudController), [CrudResourceConfig](CrudResourceConfig), [Middleware](Middleware), [RateLimiter](RateLimiter)
* Frontend and PWA -> [PWA](PWA), [PairUI.js](PairUI.js), [PairMotion.js](PairMotion.js), [PairValidation.js](PairValidation.js), [PairPush.js](PairPush.js), [PairPasskey.js](PairPasskey.js), [PwaConfig](PwaConfig), [PwaManifest](PwaManifest)
* Integrations and Runtime Extensions -> [Integrations](Integrations), [RuntimeExtensionInterface](RuntimeExtensionInterface), [AdapterRegistry](AdapterRegistry), [AmazonS3](AmazonS3), [SocialAuth](SocialAuth), [OpenStreetMap](OpenStreetMap), [GoogleMaps](GoogleMaps), [GoogleMapsClient](GoogleMapsClient), [GoogleGeocoder](GoogleGeocoder), [GooglePlacesService](GooglePlacesService), [GoogleAddress](GoogleAddress), [Mailer](Mailer), [Sendmail](SendMail), [SmtpMailer](SmtpMailer), [AmazonSes](AmazonSes), [ResendMailer](ResendMailer), [StripeGateway](StripeGateway), [OpenAIClient](OpenAIClient), [GeminiClient](GeminiClient), [ClaudeClient](ClaudeClient), [HumanChallenge](HumanChallenge), [CloudflareTurnstile](CloudflareTurnstile), [MeilisearchClient](MeilisearchClient), [SupabaseClient](SupabaseClient), [TelegramBotClient](TelegramBotClient), [WhatsAppCloudClient](WhatsAppCloudClient)
* Security and operations -> [User](User), [Session](Session), [ApiToken](ApiToken), [AuthAttemptLimiter](AuthAttemptLimiter), [Acl](Acl), [PasskeyAuth](PasskeyAuth), [Schedule](Schedule), [Log](Log), [Logger](Logger), [LogEvent](LogEvent), [ErrorLog](ErrorLog), [DatabaseLogWriter](DatabaseLogWriter), [LogEventSanitizer](LogEventSanitizer), [LogEventFingerprint](LogEventFingerprint), [Observability](Observability), [ObservabilityAdapter](ObservabilityAdapter), [ObservabilityEvent](ObservabilityEvent), [ObservabilityEventAdapter](ObservabilityEventAdapter), [SentryObservabilityAdapter](SentryObservabilityAdapter), [OpenTelemetryHttpExporter](OpenTelemetryHttpExporter), [OAuth2Client](OAuth2Client)
* Native mobile stacks -> [Mobile auth app setup](Mobile-auth-app-setup), [Mobile iOS stack](Mobile-iOS-stack), [Mobile Android stack](Mobile-Android-stack)
* Push and notifications -> [PushDispatcher](PushDispatcher), [SubscriptionRepository](SubscriptionRepository), [PushSubscription](PushSubscription), [WebPushSender](WebPushSender), [OneSignalNotification](OneSignalNotification)
* Packages and maintenance -> [InstallablePackage](InstallablePackage), [InstallablePackageRecord](InstallablePackageRecord), [Composer Dist Contents](Composer-Dist-Contents), [Module](Module), [Template](Template), [Migration](Migration), [Upgrade to v4](Upgrade-to-v4)
* UI helpers -> [SweetAlert](SweetAlert), [SweetToast](SweetToast), [IziToast](IziToast), [ChartJs](ChartJs), [ChartJsDataset](ChartJsDataset), [AppTrait](AppTrait)
* Misc helpers -> [Translator](Translator), [Locale](Locale), [Language](Language), [Country](Country), [DateRange](DateRange), [Markdown](Markdown), [Report](Report)

## Reading tips

* When a page is about a class, prefer it for method-by-method reference.
* When a page is about a feature area or hub such as [API](API) or [Integrations](Integrations), expect overview material, architecture notes, recipes, and cross-links rather than a full method inventory.
* Use `composer show viames/pair` to identify the version installed in an application. Compare its source with the matching Git tag. [Pair 4.5.1 source](https://github.com/viames/pair/tree/4.5.1/src) is the current stable baseline. This wiki follows `main`.
