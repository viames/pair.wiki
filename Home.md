# Pair framework documentation

Pair is a compact PHP framework for server-rendered applications. It combines a classic MVC flow, an ActiveRecord-oriented ORM, API tooling, and lightweight frontend utilities without forcing a heavy build chain.

This wiki tracks the current Pair v4 source on the default `main` branch.
Pair v4 is the current stable line; the `v3` branch and `3.x` tags remain available for applications on the previous maintenance line.

The most useful way to read it is to distinguish between:

* class reference pages, which explain the main methods with examples and keep secondary methods concise
* workflow and integration pages, which focus on end-to-end patterns such as API modules, PWA features, or external service integrations

## Start here

If you are new to Pair v4, begin with [index.php](index), [Application](Application), [Router](Router), [Controller](Controller), [Input](Input), [PageResponse](PageResponse), [FragmentResponse](FragmentResponse), and [ReadModel](ReadModel).
For legacy Pair v3-style modules, also read [Model](Model) and [View](View).

For project bootstrap and environment setup, read [Configuration file](Configuration-file), [htaccess](htaccess), and [Env](Env).

Pair v4 uses two official extension/package terms:

* **Installable Packages** are ZIP/manifest packages for modules, templates, providers, or custom package records, handled by [InstallablePackage](InstallablePackage) and [InstallablePackageRecord](InstallablePackageRecord).
* **Runtime Extensions** are explicit bootstrap registrations for adapters, services, UI renderers, routes, or integration configuration, handled through [RuntimeExtensionInterface](RuntimeExtensionInterface) and [AdapterRegistry](AdapterRegistry).

## Development and tests

Pair includes a lightweight PHPUnit suite for framework-level checks.

Typical local workflow:

* `composer install`
* `composer test`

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

### 2) Build a classic CRUD module

Read [Generator](Generator) -> [Controller](Controller) -> [PageResponse](PageResponse) -> [FragmentResponse](FragmentResponse) -> [ReadModel](ReadModel) -> [ActiveRecord](ActiveRecord) -> [Query](Query) -> [Form](Form).

### 3) Build a JSON API

Read [API](API) -> [ApiController](ApiController) -> [Request](Request) -> [RequestData](RequestData) -> [ApiResponse](ApiResponse) -> [JsonResponse](JsonResponse) -> [CrudController](CrudController) -> [ReadModel](ReadModel) -> [Idempotency](Idempotency).

### 4) Authentication, session, and ACL

Read [User](User) -> [Session](Session) -> [ApiToken](ApiToken) -> [AuthAttemptLimiter](AuthAttemptLimiter) -> [SocialAuth](SocialAuth) -> [Acl](Acl) -> [Rule](Rule) -> [OAuth2Token](OAuth2Token).

### 5) Native mobile API clients

Read [Mobile auth app setup](Mobile-auth-app-setup), [Mobile iOS stack](Mobile-iOS-stack), and [Mobile Android stack](Mobile-Android-stack) before wiring native apps directly to Pair authentication endpoints.

### 6) External services and integrations

Start from [Integrations](Integrations), then move to the specific service area you actually need. Optional third-party support should use Runtime Extensions and manually registered adapters:

* storage -> [AmazonS3](AmazonS3)
* social login -> [SocialAuth](SocialAuth)
* maps and geocoding -> [OpenStreetMap](OpenStreetMap), [GoogleMaps](GoogleMaps), [GoogleMapsClient](GoogleMapsClient), [GoogleGeocoder](GoogleGeocoder), [GooglePlacesService](GooglePlacesService), [GoogleAddress](GoogleAddress)
* mail delivery -> [Mailer](Mailer), [SendMail](SendMail), [SmtpMailer](SmtpMailer), [AmazonSes](AmazonSes), [ResendMailer](ResendMailer)
* payments -> [StripeGateway](StripeGateway)
* AI -> [OpenAIClient](OpenAIClient), [GeminiClient](GeminiClient), [ClaudeClient](ClaudeClient)
* anti-bot -> [HumanChallenge](HumanChallenge), [CloudflareTurnstile](CloudflareTurnstile)
* search -> [MeilisearchClient](MeilisearchClient), [SearchIndexableReadModel](SearchIndexableReadModel)
* messaging and notifications -> [TelegramBotClient](TelegramBotClient), [WhatsAppCloudClient](WhatsAppCloudClient)

## Navigation tree

* Pair framework
* Core runtime and MVC -> [Application](Application), [Router](Router), [Controller](Controller), [Input](Input), [UploadedFile](UploadedFile), [FileMediaType](FileMediaType), [ResponseInterface](ResponseInterface), [PageResponse](PageResponse), [FragmentResponse](FragmentResponse), [JsonResponse](JsonResponse), [TextResponse](TextResponse), [EmptyResponse](EmptyResponse), [Model](Model), [View](View), [Generator](Generator)
* Forms and HTML layer -> [Form](Form), [FormControl](FormControl), [FormValidationPreset](FormValidationPreset), [File](File), [UiRenderer](UiRenderer), [UiTheme](UiTheme), [UiLogBarRenderer](UiLogBarRenderer), [TemplateRenderer](TemplateRenderer), [Classes folder](Classes-folder)
* Data and ORM -> [ReadModel](ReadModel), [MapsFromRecord](MapsFromRecord), [ArraySerializableData](ArraySerializableData), [RecordMapper](RecordMapper), [Payload](Payload), [ActiveRecord](ActiveRecord), [Query](Query), [Database](Database), [Collection](Collection), [JoinClause](JoinClause), [QueryGrammar](QueryGrammar)
* API stack -> [API](API), [ApiController](ApiController), [Request](Request), [RequestData](RequestData), [AuthorizationHeader](AuthorizationHeader), [ApiResponse](ApiResponse), [ApiErrorResponse](ApiErrorResponse), [ApiToken](ApiToken), [CrudController](CrudController), [CrudResourceConfig](CrudResourceConfig), [Middleware](Middleware), [RateLimiter](RateLimiter)
* Frontend and PWA -> [PWA](PWA), [PairUI.js](PairUI.js), [PairValidation.js](PairValidation.js), [PairPush.js](PairPush.js), [PairPasskey.js](PairPasskey.js), [PwaConfig](PwaConfig), [PwaManifest](PwaManifest)
* Integrations and Runtime Extensions -> [Integrations](Integrations), [RuntimeExtensionInterface](RuntimeExtensionInterface), [AdapterRegistry](AdapterRegistry), [AmazonS3](AmazonS3), [SocialAuth](SocialAuth), [OpenStreetMap](OpenStreetMap), [GoogleMaps](GoogleMaps), [GoogleMapsClient](GoogleMapsClient), [GoogleGeocoder](GoogleGeocoder), [GooglePlacesService](GooglePlacesService), [GoogleAddress](GoogleAddress), [Mailer](Mailer), [SendMail](SendMail), [SmtpMailer](SmtpMailer), [AmazonSes](AmazonSes), [ResendMailer](ResendMailer), [StripeGateway](StripeGateway), [OpenAIClient](OpenAIClient), [GeminiClient](GeminiClient), [ClaudeClient](ClaudeClient), [HumanChallenge](HumanChallenge), [CloudflareTurnstile](CloudflareTurnstile), [MeilisearchClient](MeilisearchClient), [SupabaseClient](SupabaseClient), [TelegramBotClient](TelegramBotClient), [WhatsAppCloudClient](WhatsAppCloudClient)
* Security and operations -> [User](User), [Session](Session), [ApiToken](ApiToken), [AuthAttemptLimiter](AuthAttemptLimiter), [Acl](Acl), [PasskeyAuth](PasskeyAuth), [Schedule](Schedule), [Log](Log), [Logger](Logger), [LogEvent](LogEvent), [ErrorLog](ErrorLog), [DatabaseLogWriter](DatabaseLogWriter), [LogEventSanitizer](LogEventSanitizer), [LogEventFingerprint](LogEventFingerprint), [Observability](Observability), [SentryObservabilityAdapter](SentryObservabilityAdapter), [OpenTelemetryHttpExporter](OpenTelemetryHttpExporter)
* Native mobile stacks -> [Mobile auth app setup](Mobile-auth-app-setup), [Mobile iOS stack](Mobile-iOS-stack), [Mobile Android stack](Mobile-Android-stack)
* Misc helpers -> [Translator](Translator), [Locale](Locale), [Language](Language), [Country](Country), [DateRange](DateRange), [Markdown](Markdown)

## Topic hubs

Pair v4 explicit contracts: [Input](Input), [UploadedFile](UploadedFile), [FileMediaType](FileMediaType), [ResponseInterface](ResponseInterface), [PageResponse](PageResponse), [FragmentResponse](FragmentResponse), [JsonResponse](JsonResponse), [ReadModel](ReadModel), [MapsFromRecord](MapsFromRecord), [RecordMapper](RecordMapper), [Payload](Payload).

API hardening and consistency: [Middleware](Middleware), [ThrottleMiddleware](ThrottleMiddleware), [RateLimiter](RateLimiter), [AuthorizationHeader](AuthorizationHeader), [Idempotency](Idempotency), [QueryFilter](QueryFilter), [Resource](Resource).

Authentication, mobile, and passkeys: [User](User), [Session](Session), [ApiToken](ApiToken), [AuthAttemptLimiter](AuthAttemptLimiter), [UserRemember](UserRemember), [SocialAuth](SocialAuth), [OAuth2Token](OAuth2Token), [Mobile auth app setup](Mobile-auth-app-setup), [Mobile iOS stack](Mobile-iOS-stack), [Mobile Android stack](Mobile-Android-stack), [PasskeyAuth](PasskeyAuth), [PasskeyController](PasskeyController).

Push, notifications, and passkeys: [PushDispatcher](PushDispatcher), [SubscriptionRepository](SubscriptionRepository), [PushSubscription](PushSubscription), [WebPushSender](WebPushSender), [OneSignalNotification](OneSignalNotification), [PasskeyAuth](PasskeyAuth), [PasskeyController](PasskeyController).

UI and visual helpers: [UiRenderer](UiRenderer), [UiTheme](UiTheme), [UiLogBarRenderer](UiLogBarRenderer), [PairValidation.js](PairValidation.js), [SweetAlert](SweetAlert), [IziToast](IziToast), [ChartJs](ChartJs), [ChartJsDataset](ChartJsDataset), [Markdown](Markdown), [AppTrait](AppTrait).

Installable Packages, templates, and maintenance: [InstallablePackage](InstallablePackage), [InstallablePackageRecord](InstallablePackageRecord), [Composer Dist Contents](Composer-Dist-Contents), [Module](Module), [Template](Template), [Migration](Migration), [OAuth2Client](OAuth2Client), [Logger](Logger), [LogEvent](LogEvent), [ErrorLog](ErrorLog), [DatabaseLogWriter](DatabaseLogWriter), [LogEventSanitizer](LogEventSanitizer), [LogEventFingerprint](LogEventFingerprint), [Observability](Observability), [ObservabilityEvent](ObservabilityEvent), [ObservabilityEventAdapter](ObservabilityEventAdapter), [SentryObservabilityAdapter](SentryObservabilityAdapter), [OpenTelemetryHttpExporter](OpenTelemetryHttpExporter).

Service integrations: [Integrations](Integrations), [AmazonS3](AmazonS3), [SocialAuth](SocialAuth), [OpenStreetMap](OpenStreetMap), [GoogleMaps](GoogleMaps), [GoogleMapsClient](GoogleMapsClient), [GoogleGeocoder](GoogleGeocoder), [GooglePlacesService](GooglePlacesService), [GoogleAddress](GoogleAddress), [Mailer](Mailer), [SendMail](SendMail), [SmtpMailer](SmtpMailer), [AmazonSes](AmazonSes), [ResendMailer](ResendMailer), [StripeGateway](StripeGateway), [OpenAIClient](OpenAIClient), [GeminiClient](GeminiClient), [ClaudeClient](ClaudeClient), [HumanChallenge](HumanChallenge), [CloudflareTurnstile](CloudflareTurnstile), [MeilisearchClient](MeilisearchClient), [SearchIndexableReadModel](SearchIndexableReadModel), [SupabaseClient](SupabaseClient), [TelegramBotClient](TelegramBotClient), [WhatsAppCloudClient](WhatsAppCloudClient).

## Reading tips

* When a page is about a class, prefer it for method-by-method reference.
* When a page is about a feature area or hub such as [API](API) or [Integrations](Integrations), expect overview material, architecture notes, recipes, and cross-links rather than a full method inventory.
* When you need the exact runtime behavior, trust the class pages aligned with the current codebase under `/Users/viames/Sites/pair`.
