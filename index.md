# Pair framework: index.php

This is the single entry point of a Pair web application. It initializes Composer and starts the framework runtime.

In current Pair versions, the preferred bootstrap is:

```php
<?php

use Pair\Core\Application;

require dirname(__DIR__) . '/vendor/autoload.php';

$app = Application::getInstance();
$app->run();
```

## Optional configuration in `index.php`

### Add guest modules/actions

Use this if some modules (or actions) must be accessible without authentication.

```php
$app->guestModule('catalog'); // all actions of catalog module
$app->guestModule('oauth2');  // common OAuth2 use case
$app->guestModule('public', ['status', 'ping']); // selected actions only
```

### Customize API module names

By default, Pair treats `api` as API module. You can extend/override it:

```php
$app->setApiModules(['api', 'v1']);
```

### Headless mode (CLI / background scripts)

For scripts that should not render HTML:

```php
Application::getInstance()
    ->headless()
    ->run();
```

## Extended bootstrap example

If you need app-level startup customization:

```php
<?php

use Pair\Core\Application;

require dirname(__DIR__) . '/vendor/autoload.php';

$app = Application::getInstance();

// guest access rules
$app->guestModule('oauth2');
$app->guestModule('public', ['status']);

// optional: custom API module names
$app->setApiModules(['api', 'v1']);

// run API or MVC automatically depending on route
$app->run();
```

## Notes

* `Application::run()` automatically routes either MVC or API requests.
* Environment variables are loaded from `APPLICATION_PATH/.env`.
* Pair v3 uses `guestModule(...)` for unauthenticated module/action access.
* You usually do not need to call separate legacy boot methods manually.

See also: [Application](Application), [Router](Router), [API](API).
