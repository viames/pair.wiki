# Pair framework documentation

Pair is a compact PHP framework for server-rendered applications. It combines a classic MVC flow, an ActiveRecord-oriented ORM, API tooling, and lightweight frontend utilities without forcing a heavy build chain.

This wiki follows the current `v3` codebase and is intentionally organized with shallow entry points: start from one area, then continue through each page's `See also` links.

## Start here

If you are new to Pair, begin with [Application](Application), [Router](Router), [Controller](Controller), [Model](Model), and [View](View).

For project bootstrap and environment setup, read [Configuration file](Configuration-file), [index.php](index), and [htaccess](htaccess).

## Navigation tree (shallow)

Pair framework  
├─ Core runtime and MVC -> [Application](Application), [Router](Router), [Controller](Controller), [Model](Model), [View](View)  
├─ Forms and HTML layer -> [Form](Form), [FormControl](FormControl), [Classes folder](Classes-folder)  
├─ Data and ORM -> [ActiveRecord](ActiveRecord), [Query](Query), [Database](Database), [Collection](Collection)  
├─ API stack -> [API](API), [ApiController](ApiController), [Request](Request), [ApiResponse](ApiResponse), [CrudController](CrudController)  
├─ Frontend and PWA -> [PWA](PWA), [PairUI.js](PairUI.js), [PairPush.js](PairPush.js), [PairPasskey.js](PairPasskey.js)  
├─ Integrations -> [AmazonS3](AmazonS3), [Mailer](Mailer), [SendMail](SendMail), [SmtpMailer](SmtpMailer), [AircallAPI](AircallAPI), [AircallClient](AircallClient)  
└─ Security and operations -> [User](User), [Session](Session), [Acl](Acl), [Schedule](Schedule), [Log](Log), [ErrorLog](ErrorLog)

## Topic hubs

API hardening and consistency: [Middleware](Middleware), [ThrottleMiddleware](ThrottleMiddleware), [RateLimiter](RateLimiter), [Idempotency](Idempotency), [QueryFilter](QueryFilter).

Push, notifications, and passkeys: [PushDispatcher](PushDispatcher), [SubscriptionRepository](SubscriptionRepository), [PushSubscription](PushSubscription), [WebPushSender](WebPushSender), [OneSignalNotification](OneSignalNotification), [PasskeyAuth](PasskeyAuth), [PasskeyController](PasskeyController).

UI and visual helpers: [SweetAlert](SweetAlert), [IziToast](IziToast), [ChartJs](ChartJs), [ChartJsDataset](ChartJsDataset), [Markdown](Markdown), [AppTrait](AppTrait).

Locale and internationalization: [Translator](Translator), [Locale](Locale), [Language](Language), [Country](Country).

Query internals and date windows: [JoinClause](JoinClause), [QueryGrammar](QueryGrammar), [DateRange](DateRange).

Plugins, templates, and maintenance: [Plugin](Plugin), [PluginBase](PluginBase), [Module](Module), [Template](Template), [Report](Report), [Migration](Migration), [InsightHub](InsightHub), [OAuth2Client](OAuth2Client).

## Suggested paths

### 1) Build a classic CRUD module

Start with [Controller](Controller), [Model](Model), [View](View), then continue with [Form](Form), [FormControl](FormControl), [ActiveRecord](ActiveRecord), and [Query](Query).

### 2) Build an API endpoint

Start with [API](API), [ApiController](ApiController), [Request](Request), [ApiResponse](ApiResponse), then add [Middleware](Middleware) and [RateLimiter](RateLimiter).

### 3) Add PWA + push support

Start with [PWA](PWA), [PairPush.js](PairPush.js), [PushDispatcher](PushDispatcher), and [WebPushSender](WebPushSender).

### 4) Work on integrations

Start with [AmazonS3](AmazonS3) or [AircallAPI](AircallAPI), then branch to [Mailer](Mailer), [SendMail](SendMail), [TelegramSender](TelegramSender), or [StripeGateway](StripeGateway) as needed.
