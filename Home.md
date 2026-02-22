# Pair framework documentation

Pair is a compact PHP framework for server-rendered applications, with MVC, ActiveRecord, API helpers, and lightweight frontend utilities in plain JavaScript.

This wiki reflects the current `v3` codebase.

## Start here

* [Application](Application)
* [Controller](Controller)
* [Router](Router)
* [View](View)
* [Widget](Widget)
* [Model](Model)
* [ActiveRecord](ActiveRecord)
* [Collection](Collection)
* [Query](Query)
* [Database](Database)
* [index.php](index)
* [.htaccess](htaccess)
* [.env / configuration](Configuration-file)

## Frontend assets (no build step)

* [PairUI.js](PairUI.js)
* [PairPush.js](PairPush.js)
* [PWA helpers (PairPWA/PairSW/PairRouter/PairSkeleton/PairDevice)](PWA)
* [PwaConfig](PwaConfig)
* [PwaManifest](PwaManifest)

## API and backend integrations

* [API (ApiController, CrudController, middleware, idempotency)](API)
* [ApiController](ApiController)
* [ApiExposable](ApiExposable)
* [CrudController](CrudController)
* [ApiResponse](ApiResponse)
* [Request](Request)
* [Idempotency](Idempotency)
* [QueryFilter](QueryFilter)
* [Middleware](Middleware)
* [MiddlewarePipeline](MiddlewarePipeline)
* [CorsMiddleware](CorsMiddleware)
* [ThrottleMiddleware](ThrottleMiddleware)
* [Resource](Resource)
* [RateLimiter](RateLimiter)
* [AppTrait](AppTrait)

## Push backend

* [PushDispatcher](PushDispatcher)
* [SubscriptionRepository](SubscriptionRepository)
* [WebPushSender](WebPushSender)
* [VapidConfig](VapidConfig)
* [Notification](Notification)
* [DeliveryResult](DeliveryResult)

## Main namespaces

### Core

* Application
* Controller
* Env
* Logger
* Model
* Router
* View

### Api

* ApiController
* ApiResponse
* CrudController
* Request
* Resource
* QueryFilter
* Middleware
* MiddlewarePipeline
* CorsMiddleware
* ThrottleMiddleware
* RateLimiter
* Idempotency
* OpenApi\\SpecGenerator
* OpenApi\\SchemaGenerator

### Push

* Notification
* DeliveryResult
* SubscriptionRepository
* WebPushSender
* PushDispatcher
* VapidConfig

### Orm

* ActiveRecord
* Collection
* Database
* Query
* QueryGrammar
* JoinClause

### Helpers

* ChartJs
* ChartJsDataset
* DateRange
* Log
* LogBar
* Mailer
* Markdown
* Options
* Plugin
* PluginBase
* Post
* PwaConfig
* PwaManifest
* Schedule
* Translator
* Upload
* Utilities

### Services

* AmazonS3
* AmazonSes
* ElkLogger
* InsightHub
* OneSignalNotification
* Report
* SendMail
* SmtpMailer
* StripeGateway
* TelegramSender

### Html

* Form
* FormControl + FormControls/*
* TemplateRenderer
* Widget
* Menu
* BootstrapMenu
* Breadcrumb
* Pagination
* IziToast
* SweetAlert

### Exceptions / Traits

* ApiException
* AjaxException
* AppException
* CriticalException
* ErrorCodes
* PairException
* AppTrait
* LogTrait

## Typical project structure

The [pair_boilerplate](https://github.com/viames/pair_boilerplate) project is the recommended starting point.

Typical app tree:

* [classes](Classes-folder)/
* migrations/
* modules/
* public/
* temp/
* templates/
* translations/
* vendor/
* widget/
* [.env](Configuration-file)
* [.htaccess](htaccess)
* composer.json
* [routes.php](Router) (optional)
