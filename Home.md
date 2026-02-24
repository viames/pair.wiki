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
* [JoinClause](JoinClause)
* [QueryGrammar](QueryGrammar)
* [Options](Options)
* [Utilities](Utilities)
* [Translator](Translator)
* [Upload](Upload)
* [FormControl](FormControl)
* [IziToast](IziToast)
* [SweetAlert](SweetAlert)
* [Menu](Menu)
* [Pagination](Pagination)
* [Locale](Locale)
* [User](User)
* [Session](Session)
* [OAuth2Token](OAuth2Token)
* [Acl](Acl)
* [Rule](Rule)
* [Template](Template)
* [PushSubscription](PushSubscription)
* [UserPasskey](UserPasskey)
* [UserRemember](UserRemember)
* [SmtpMailer](SmtpMailer)
* [LogBar](LogBar)
* [ChartJs](ChartJs)
* [Markdown](Markdown)
* [Text](Text)
* [Select](Select)
* [Checkbox](Checkbox)
* [Textarea](Textarea)
* [index.php](index)
* [.htaccess](htaccess)
* [.env / configuration](Configuration-file)

## Frontend assets (no build step)

* [PairUI.js](PairUI.js)
* [PairPush.js](PairPush.js)
* [PairPasskey.js](PairPasskey.js)
* [PWA helpers (PairPWA/PairSW/PairRouter/PairSkeleton/PairDevice)](PWA)
* [PwaConfig](PwaConfig)
* [PwaManifest](PwaManifest)

## API and backend integrations

* [API (ApiController, CrudController, middleware, idempotency)](API)
* [ApiController](ApiController)
* [PasskeyController](PasskeyController)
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
* [PasskeyAuth](PasskeyAuth)
* [AppTrait](AppTrait)
* [SpecGenerator](SpecGenerator)
* [SchemaGenerator](SchemaGenerator)

## Push backend

* [PushDispatcher](PushDispatcher)
* [SubscriptionRepository](SubscriptionRepository)
* [WebPushSender](WebPushSender)
* [VapidConfig](VapidConfig)
* [Notification](Notification)
* [DeliveryResult](DeliveryResult)
* [TemplateRenderer](TemplateRenderer)

## Integrations

* [Mailer](Mailer)
* [SendMail](SendMail)
* [AmazonS3](AmazonS3)
* [AmazonSes](AmazonSes)
* [StripeGateway](StripeGateway)
* [TelegramSender](TelegramSender)
* [OneSignalNotification](OneSignalNotification)
* [AircallClient](AircallClient)
* [Report](Report)
* [ElkLogger](ElkLogger)
* [InsightHub](InsightHub)

## Core operations

* [Schedule](Schedule)
* [ScheduleLog](ScheduleLog)
* [DateRange](DateRange)
* [Plugin](Plugin)
* [PluginBase](PluginBase)
* [Module](Module)
* [OAuth2Client](OAuth2Client)
* [Audit](Audit)
* [ErrorLog](ErrorLog)
* [Log](Log)
* [LogTrait](LogTrait)
* [Group](Group)
* [Language](Language)
* [Country](Country)
* [Migration](Migration)
* [ChartJsDataset](ChartJsDataset)
* [Post](Post)

## Navigation and menus

* [Menu](Menu)
* [BootstrapMenu](BootstrapMenu)
* [MenuEntry](MenuEntry)
* [Breadcrumb](Breadcrumb)
* [Pagination](Pagination)

## Form controls (additional)

* [Address](Address)
* [Button](Button)
* [Color](Color)
* [Date](Date)
* [Datetime](Datetime)
* [Email](Email)
* [File](File)
* [Hidden](Hidden)
* [Image](Image)
* [Meter](Meter)
* [Month](Month)
* [Number](Number)
* [Password](Password)
* [Progress](Progress)
* [Search](Search)
* [Tel](Tel)
* [Time](Time)
* [Toggle](Toggle)
* [Url](Url)

## Exceptions

* [PairException](PairException)
* [AppException](AppException)
* [ApiException](ApiException)
* [AjaxException](AjaxException)
* [CriticalException](CriticalException)
* [ErrorCodes](ErrorCodes)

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
* PasskeyController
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
* AircallClient
* ElkLogger
* InsightHub
* OneSignalNotification
* Report
* SendMail
* SmtpMailer
* PasskeyAuth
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
