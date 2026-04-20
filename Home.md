# Pair framework documentation

Pair is a compact PHP framework for server-rendered applications. It combines a classic MVC flow, an ActiveRecord-oriented ORM, API tooling, and lightweight frontend utilities without forcing a heavy build chain.

This wiki primarily follows the stable Pair v3 line in `/Users/viames/Sites/pair`.
The `v3` branch and the `3.x` tags are the current stable reference, while the default `main` branch is now used for Pair v4 alpha development and may temporarily diverge from these pages.

The most useful way to read it is to distinguish between:

* class reference pages, which explain the main methods with examples and keep secondary methods concise
* workflow and integration pages, which focus on end-to-end patterns such as API modules, PWA features, or external service integrations

## Start here

If you are new to Pair, begin with [index.php](index), [Application](Application), [Router](Router), [Controller](Controller), [Model](Model), and [View](View).

For project bootstrap and environment setup, read [Configuration file](Configuration-file), [htaccess](htaccess), and [Env](Env).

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

Read [index.php](index) -> [Application](Application) -> [Router](Router) -> [Controller](Controller) -> [View](View).

### 2) Build a classic CRUD module

Read [Controller](Controller) -> [Model](Model) -> [View](View) -> [ActiveRecord](ActiveRecord) -> [Query](Query) -> [Form](Form).

### 3) Build a JSON API

Read [API](API) -> [ApiController](ApiController) -> [Request](Request) -> [ApiResponse](ApiResponse) -> [CrudController](CrudController) -> [Idempotency](Idempotency).

### 4) Authentication, session, and ACL

Read [User](User) -> [Session](Session) -> [Acl](Acl) -> [Rule](Rule) -> [OAuth2Token](OAuth2Token).

### 5) External services and integrations

Start from [Integrations](Integrations), then move to the specific service area you actually need:

* storage -> [AmazonS3](AmazonS3)
* maps and geocoding -> [GoogleMaps](GoogleMaps), [GoogleMapsClient](GoogleMapsClient), [GoogleGeocoder](GoogleGeocoder), [GooglePlacesService](GooglePlacesService), [GoogleAddress](GoogleAddress)
* mail delivery -> [Mailer](Mailer), [SendMail](SendMail), [SmtpMailer](SmtpMailer)
* payments -> [StripeGateway](StripeGateway)
* messaging and notifications -> [TelegramBotClient](TelegramBotClient), [WhatsAppCloudClient](WhatsAppCloudClient)

## Navigation tree

* Pair framework
* Core runtime and MVC -> [Application](Application), [Router](Router), [Controller](Controller), [Model](Model), [View](View), [Generator](Generator)
* Forms and HTML layer -> [Form](Form), [FormControl](FormControl), [TemplateRenderer](TemplateRenderer), [Classes folder](Classes-folder)
* Data and ORM -> [ActiveRecord](ActiveRecord), [Query](Query), [Database](Database), [Collection](Collection), [JoinClause](JoinClause), [QueryGrammar](QueryGrammar)
* API stack -> [API](API), [ApiController](ApiController), [Request](Request), [ApiResponse](ApiResponse), [CrudController](CrudController), [Middleware](Middleware), [RateLimiter](RateLimiter)
* Frontend and PWA -> [PWA](PWA), [PairUI.js](PairUI.js), [PairPush.js](PairPush.js), [PairPasskey.js](PairPasskey.js), [PwaConfig](PwaConfig), [PwaManifest](PwaManifest)
* Integrations -> [Integrations](Integrations), [AmazonS3](AmazonS3), [GoogleMaps](GoogleMaps), [GoogleMapsClient](GoogleMapsClient), [GoogleGeocoder](GoogleGeocoder), [GooglePlacesService](GooglePlacesService), [GoogleAddress](GoogleAddress), [Mailer](Mailer), [SendMail](SendMail), [SmtpMailer](SmtpMailer), [StripeGateway](StripeGateway), [TelegramBotClient](TelegramBotClient), [WhatsAppCloudClient](WhatsAppCloudClient)
* Security and operations -> [User](User), [Session](Session), [Acl](Acl), [PasskeyAuth](PasskeyAuth), [Schedule](Schedule), [Log](Log), [ErrorLog](ErrorLog)
* Misc helpers -> [Translator](Translator), [Locale](Locale), [Language](Language), [Country](Country), [DateRange](DateRange), [Markdown](Markdown)

## Topic hubs

API hardening and consistency: [Middleware](Middleware), [ThrottleMiddleware](ThrottleMiddleware), [RateLimiter](RateLimiter), [Idempotency](Idempotency), [QueryFilter](QueryFilter), [Resource](Resource).

Push, notifications, and passkeys: [PushDispatcher](PushDispatcher), [SubscriptionRepository](SubscriptionRepository), [PushSubscription](PushSubscription), [WebPushSender](WebPushSender), [OneSignalNotification](OneSignalNotification), [PasskeyAuth](PasskeyAuth), [PasskeyController](PasskeyController).

UI and visual helpers: [SweetAlert](SweetAlert), [IziToast](IziToast), [ChartJs](ChartJs), [ChartJsDataset](ChartJsDataset), [Markdown](Markdown), [AppTrait](AppTrait).

Plugins, templates, and maintenance: [Plugin](Plugin), [PluginBase](PluginBase), [Module](Module), [Template](Template), [Migration](Migration), [InsightHub](InsightHub), [OAuth2Client](OAuth2Client).

Service integrations: [Integrations](Integrations), [AmazonS3](AmazonS3), [GoogleMaps](GoogleMaps), [GoogleMapsClient](GoogleMapsClient), [GoogleGeocoder](GoogleGeocoder), [GooglePlacesService](GooglePlacesService), [GoogleAddress](GoogleAddress), [Mailer](Mailer), [SendMail](SendMail), [SmtpMailer](SmtpMailer), [StripeGateway](StripeGateway), [TelegramBotClient](TelegramBotClient), [WhatsAppCloudClient](WhatsAppCloudClient).

## Reading tips

* When a page is about a class, prefer it for method-by-method reference.
* When a page is about a feature area or hub such as [API](API) or [Integrations](Integrations), expect overview material, architecture notes, recipes, and cross-links rather than a full method inventory.
* When you need the exact runtime behavior, trust the class pages aligned with the current codebase under `/Users/viames/Sites/pair`.
