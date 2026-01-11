# Pair framework documentation

Welcome to the wiki pages of Pair PHP framework. Pair is a compact PHP framework, ideal for medium or small web projects. The following list shows all classes that compose it and explains its functionality.

## Assets

* [PairUI.js](https://github.com/viames/pair/wiki/PairUI.js)
* [PairPush.js](https://github.com/viames/pair/wiki/PairPush.js)

## Namespace

### Core

* [Application](https://github.com/viames/pair/wiki/Application)
* [Controller](https://github.com/viames/pair/wiki/Controller)
* [Env](https://github.com/viames/pair/wiki/Env)
* [Logger](https://github.com/viames/pair/wiki/Logger)
* [Model](https://github.com/viames/pair/wiki/Model)
* [Router](https://github.com/viames/pair/wiki/Router)
* [View](https://github.com/viames/pair/wiki/View)

### Exceptions

* ApiException
* AppException
* CriticalException
* ErrorCodes
* PairException

### Helpers

* Chrf
* LogBar
* Mailer
* Options
* Plugin
* PluginInterface
* Post
* Schedule
* Translator
* Upload
* Utilities

### Html

* FormControls
    * Address
    * Button
    * Checkbox
    * Color
    * Date
    * Datetime
    * Email
    * File
    * Hidden
    * Image
    * Month
    * Number
    * Password
    * Search
    * Select
    * Tel
    * Text
    * Textarea
    * Time
    * Url
* BootstrapMenu
* Breadcrumb
* [Form](https://github.com/viames/pair/wiki/Form)
* FormControl
* IziToast
* Menu
* Pagination
* SweetAlert
* Widget

### Models

* Acl
* Audit
* Country
* ErrorLog
* Group
* Language
* Locale
* Migration
* Module
* Oauth2Client
* Oauth2Token
* Rule
* ScheduleLog
* Session
* Template
* Token
* User
* UserRemember

### Orm

* [ActiveRecord](https://github.com/viames/pair/wiki/ActiveRecord)
* [Collection](https://github.com/viames/pair/wiki/Collection)
* Database
* Query

### Services

* AmazonS3
* AmazonSes
* ElkLogger
* InsightHub
* Report
* SendMail
* SmtpMailer
* TelegramNotifier

### Traits

* AppTrait
* LogTrait

## Web project structure

The [Pair_boilerplate](https://github.com/viames/pair_boilerplate) is a good starting point to create your new web project in an instant thanks to the PHP Pair framework using the [installer](https://github.com/viames/pair_boilerplate/wiki/installer) wizard. In the created project, you will find the following files and folders structure:

* [classes](https://github.com/viames/pair/wiki/Classes-folder)/
* migrations/
* modules/
* public/
  * assets/
  * css/
  * img/
  * js/
  * [.htaccess](https://github.com/viames/pair/wiki/htaccess)
  * [index.php](https://github.com/viames/pair/wiki/index)
  * robots.txt
* temp/
* templates/
* translations/
* vendor/
* widget/
* [.env](https://github.com/viames/pair/wiki/Configuration-file)
* [.htaccess](https://github.com/viames/pair/wiki/htaccess)
* composer.json
* composer.lock
* cronjob.php
* migrate-cli.php
* [routes.php](https://github.com/viames/pair/wiki/Router) _(optional)_