# Pair framework: Application class

The `Application` class is the **core singleton** of Pair. It is responsible for bootstrapping the runtime environment, routing the current request, and (when running on the web) rendering the response.

In addition, it provides a few pragmatic “app-level services” that are used everywhere in Pair applications:

- a small **in-memory state** (for the current request)
- a **persistent state** stored in browser cookies (useful across redirects)
- a **toast + modal queue** that survives redirects and is rendered on page load
- a collector for **CSS / JS assets** to be printed by the layout template
- a lightweight **ActiveRecord object cache** (per request / per process)
- app-scoped native PHP session cookie configuration
- a process-local [`AdapterRegistry`](AdapterRegistry) for explicitly registered extension adapters, commonly published by Runtime Extensions
- lightweight runtime spans through [`Observability`](Observability) when enabled

> Pair loads environment variables from `APPLICATION_PATH/.env` through the [`Env`](Env) class.

---

## Quick start

A typical Pair app starts from `public/index.php` and looks like this:

```php
use Pair\Core\Application;

require __DIR__ . '/../vendor/autoload.php';

$app = Application::getInstance();
$app->setToastDriver('sweetalert');
$app->run();
```

Pair renders native HTML by default. Call `uiFramework(...)` only when the app wants framework-aware helper markup, for example Bootstrap or Bulma.

For CLI scripts (no HTML output, no sessions), enable headless mode:

```php
use Pair\Core\Application;

$app = Application::getInstance()->headless();
$app->run();
```

---

## What happens at startup

`Application::getInstance()` triggers the private constructor and performs these core tasks:

1. Forces PHP error reporting to `E_ALL` and enables `display_errors`.
2. Defines `APPLICATION_PATH` (project root, without trailing slash).
3. If `.env` is missing and `APPLICATION_PATH/installer/start.php` exists, starts the installer and stops execution.
4. Loads `.env` via `Env::load()`, which caches the normalized environment for the current PHP process.
5. Defines runtime constants via `defineConstants()`:
   - `PAIR_FOLDER` (Pair folder path relative to `APPLICATION_PATH`)
   - `TEMP_PATH` (temporary directory path)
   - `BASE_TIMEZONE` (UTC if `UTC_DATE=true`, otherwise PHP default)
   - `URL_PATH` (base URL path, or `null` on CLI)
   - `BASE_HREF` (absolute base URL with trailing slash, or `null` on CLI)
6. Registers Pair error/exception handlers via [`Logger`](Logger).
7. Initializes routing via [`Router`](Router) and parses the current route.
8. If `DB_UTF8=true`, calls `Database::setUtf8unicode()` to reapply the connection's Unicode settings. See [Database](Database#mysql-compatibility-and-unicode) for the default charset, including direct CLI use and `DB_UTF8=false`.
9. In web mode (not headless), starts an output buffer and restores queued modals/toasts from cookies.

A missing `.env` without an installer terminates startup with `LOADING_ENV_FILE` after constants are initialized and before logger/routing setup. Defaults alone do not configure an application.

Origin gzip uses `PAIR_ORIGIN_GZIP`:

* `auto` starts `ob_gzhandler` only when the client accepts gzip and Pair does not detect an edge compression layer such as Cloudflare
* `on` starts `ob_gzhandler` whenever PHP can safely do so
* `off` keeps the normal output buffer

Pair also skips `ob_gzhandler` when PHP `zlib.output_compression` is already enabled.

Pair uses [`FilesystemMetadata`](FilesystemMetadata) during bootstrap to cache module controller file discovery for the current PHP process. If a long-running command or generator creates controller files and then dispatches a request in the same process, clear the related metadata before dispatching.

---

## Methods

### `Application::getInstance(): Application`

Creates (or returns) the singleton `Application` instance.

```php
$app = Application::getInstance();
```

---

### `Application::run(): void`

Runs the current request.

- Internally, `run()` calls `initializeController()` and then `renderTemplate()`.
- If the current module matches one of the configured **API modules**, Pair executes the API pipeline and exits without rendering a template.
- Otherwise Pair initializes the web session when needed, runs the MVC controller, renders the view, and finally renders the selected template unless the app is headless.
- Pair resolves the configured landing route only for a loaded authenticated user; anonymous placeholder models never trigger ACL-backed landing queries.
- When observability is enabled, Pair records an `app.run` span for normal web flows and focused spans for API/web controller actions.

```php
$app = Application::getInstance();
$app->run();
```

See also: `Application::setApiModules()`.

---

### `Application::uiFramework(string $framework): static`

Selects the UI framework used by Pair HTML helpers during the current runtime.

Supported values currently include:

- `native` (default, no Bootstrap/Bulma classes)
- `bootstrap`
- `bulma`

```php
$app = Application::getInstance();
$app->uiFramework('bootstrap');
```

Use `bulma` instead when the application layout is based on Bulma.

This affects helpers that already provide framework-aware rendering, such as `Form`, `Pagination`, and `Utilities::showNoDataAlert()`.
Unsupported values raise an `InvalidArgumentException`.
Custom UI renderers can be registered through [`UiRenderer`](UiRenderer) before calling this method.
Use `UiTheme::registerRendererClass(...)` for class-based lazy registration when the custom renderer has no constructor arguments.

---

### `Application::adapters(): AdapterRegistry`

Returns the process-local adapter registry.

```php
$payments = $app->adapters()->require('payments', StripeGateway::class);
```

Adapters are registered manually. Pair does not auto-discover provider packages.

---

### `Application::setAdapter(string $name, object $adapter): static`

Registers or replaces one adapter for a capability.

```php
use Pair\Core\AdapterKeys;

$app->setAdapter(AdapterKeys::PAYMENTS, $stripeGateway);
```

---

### `Application::adapter(string $name, ?string $expectedType = null): ?object`

Returns a registered adapter or `null`. If a factory was registered through `$app->adapters()->setFactory()`, the first lookup builds the instance. When `$expectedType` is provided, Pair verifies the adapter implements that contract.

---

### `Application::hasAdapter(string $name): bool`

Returns whether a capability has a registered instance or factory without creating a client. See [AdapterRegistry](AdapterRegistry).

---

### `Application::registerRuntimeExtension(RuntimeExtensionInterface $extension): static`

Registers one Runtime Extension explicitly.

```php
$app->registerRuntimeExtension(new StripeExtension());
```

Runtime Extensions receive the `Application` instance and may register adapters, routes, UI renderers, or runtime configuration. There is no automatic discovery.

---

### `Application::setToastDriver(string $driver): void`

Configures the toast driver used by server-side helpers and exposed to `PairUI.toast`.

```php
$app = Application::getInstance();
$app->setToastDriver('sweetalert');
```

Supported aliases include `izitoast`, `sweetalert`, `sweetalert2`, and `swal`.

### `Application::setToastPosition(string $position): void`

Configures the global default toast position for both PHP toasts and client-side `PairUI.toast` calls.

```php
$app = Application::getInstance();
$app->setToastPosition('topRight');
```

Accepted values include Pair aliases such as `topRight`, `topLeft`, `bottomRight`,
`bottomLeft`, `topCenter`, `bottomCenter`, `center`, plus SweetAlert2 aliases such as
`top-end` and `bottom-start`.

When this method is not called, Pair leaves the native default position of the active toast driver unchanged.

---

### `Application::initializeController(): void`

Runs the routing, session/API bootstrap, controller action, and view rendering, but does not render the outer template yet.

This is useful for advanced bootstraps, tests, or instrumentation that need to inject template variables after the controller has executed.

```php
$app = Application::getInstance();
$app->initializeController();

$app->var('buildNumber', '2026.03.26');
```

---

### `Application::renderTemplate(): void`

Renders the selected template around the already generated page content.

This method does nothing for API modules and headless executions.

```php
$app = Application::getInstance();
$app->initializeController();
$app->renderTemplate();
```

---

### `Application::headless(bool $on = true): static`

Enable/disable **headless mode**. When enabled, Pair avoids producing HTML output (useful for CLI scripts).

```php
Application::getInstance()
    ->headless()
    ->run();
```

---

### `Application::configureNativeSessionCookie(): void`

Configures PHP's native session cookie before `session_start()`.

Pair v4 uses an app-specific session cookie name instead of the shared `PHPSESSID` default. The name is derived from `APP_NAME` through `getCookiePrefix()` and ends with `Session`.

```php
Application::configureNativeSessionCookie();
session_start();
```

The cookie path is derived from `URL_PATH`, so multiple local Pair apps on the same host do not compete for the same native PHP session.

### `Application::getSessionCookieName(): string`

Returns the native PHP session cookie name for the current app.

```php
$cookieName = Application::getSessionCookieName();
```

### `Application::getSessionCookieParams(int $expires): array`

Returns cookie parameters for the native PHP session cookie.

Pair uses `SameSite=Lax`, `HttpOnly=true`, and sets `secure=true` when the request is effectively HTTPS, including common reverse-proxy headers.

```php
$params = Application::getSessionCookieParams(0);
```

---

### `Application::getEnvironment(): string`

Returns the current environment based on `APP_ENV`:

- `development`
- `staging`
- `production` (default)

```php
if (Application::getEnvironment() === 'development') {
    // dev-only behavior
}
```

---

### `Application::isCli(): bool`

Returns `true` when Pair is running from CLI (`php_sapi_name() === 'cli'`).

```php
if (Application::isCli()) {
    // avoid redirects, sessions, output, ...
}
```

---

## State variables

Application exposes two kinds of “state”:

- **state**: stored only in memory for the current request (`$this->state`)
- **persistentState**: stored in cookies to survive redirects (`$this->persistentState`)

### `Application::setState(string $name, mixed $value): void`

Sets a state variable (in-memory only).

```php
$app = Application::getInstance();
$app->setState('filters', ['year' => 2026]);
```

### `Application::getState(string $name): mixed`

Returns a state variable or `null` when missing.

```php
$filters = $app->getState('filters') ?? [];
```

### `Application::issetState(string $name): bool`

Checks if a state variable exists (even if its value is `null`).

```php
if ($app->issetState('filters')) {
    // ...
}
```

### `Application::unsetState(string $name): void`

Deletes an in-memory state variable.

```php
$app->unsetState('filters');
```

---

### `Application::getTimeZone(): \DateTimeZone`

Returns the session time zone when available and valid. Otherwise Pair uses `BASE_TIMEZONE`, falling back to UTC if a minimal bootstrap has not defined that constant.

---

## Persistent state (cookies)

Persistent state is useful for “flash” values across redirects (messages, form errors, UI state, etc.).

> Values are stored through `serialize()` in a cookie whose name is derived from `APP_NAME` (see `getCookiePrefix()`).
> When reading, Pair unserializes with a whitelist of allowed classes for security. Reserved cookie names are defined in `Application::RESERVED_COOKIE_NAMES`.

### `Application::setPersistentState(string $stateName, mixed $value): void`

Stores a value in a cookie for later retrieval.

- Cookie lifetime: **30 days**
- If `setcookie()` returns `false`, Pair throws `\Exception` with [`ErrorCodes::COOKIE_ERROR`](ErrorCodes). The current request retains the last accepted value. A rejected first write leaves the key unset.

```php
$app = Application::getInstance();

// store form data for the next request
$app->setPersistentState('signup_form', [
    'email' => 'user@example.com',
    'name'  => 'John',
]);

$app->redirect('user/signup');
```

### `Application::getPersistentState(string $stateName): mixed`

Retrieves a persistent state value from cookies, or `null` when missing.

```php
$form = $app->getPersistentState('signup_form');

if ($form) {
    // ...
    $app->unsetPersistentState('signup_form');
}
```

### `Application::issetPersistentState(string $stateName): bool`

Checks whether a persistent state exists (either already loaded or still in cookies).

```php
if ($app->issetPersistentState('signup_form')) {
    // ...
}
```

### `Application::unsetPersistentState(string $stateName): void`

Removes a persistent state cookie.

```php
$app->unsetPersistentState('signup_form');
```

### `Application::unsetAllPersistentStates(): void`

Removes all cookies belonging to the current Pair application (by cookie prefix).

```php
$app->unsetAllPersistentStates();
```

---

## Toast notifications and modal dialogs

Pair can queue toast notifications (`IziToast`) and a single modal (`SweetAlert`) that are rendered on the next page load.

### `Application::toast(string $title, string $message = '', ?string $type = null): IziToast|SweetToast`

Queues a toast notification for the current request.

```php
$app = Application::getInstance();

$app->toast('Saved', 'The record has been updated.', 'success');
$app->toast('Heads up', 'This action cannot be undone.', 'warning');
```

### `Application::toastError(string $title, string $message = ''): IziToast|SweetToast`

Convenience wrapper for an error toast.

```php
$app->toastError('Invalid data', 'Please fix the highlighted fields.');
```

### `Application::makeToastNotificationsPersistent(): void`

Stores the current queued toasts so they can be restored on the next request (typical before redirect).

```php
$app->toast('Saved', 'Ok', 'success');
$app->makeToastNotificationsPersistent();
$app->redirect('orders');
```

### `Application::modal(string $title, string $text, ?string $icon = null): SweetAlert`

Sets a modal to be displayed on the next page load and returns the `SweetAlert` object (so you can further customize it, if needed).

```php
$app->modal('Welcome', 'Your account is ready.', 'success');
```

### `Application::persistentModal(string $title, string $text, ?string $icon = null): void`

Queues a modal to be shown on the next request by storing it into persistent state (`Modal` cookie).

```php
$app->persistentModal('Session expired', 'Please login again.', 'warning');
$app->redirect('user/login');
```

### `Application::getAllNotificationsMessages(): array`

Returns plain-text messages for the current modal and all queued toasts (useful for logging/audit).

```php
$messages = Application::getInstance()->getAllNotificationsMessages();
```

### Redirect helpers with notifications

These helpers queue notifications, persist them, and then redirect:

- `Application::toastRedirect(string $title, string $message = '', ?string $url = null): void` (success)
- `Application::toastErrorRedirect(string $title, string $message = '', ?string $url = null): void` (error)

```php
$app->toastRedirect('Saved', 'Everything OK', 'orders');
$app->toastErrorRedirect('Error', 'Something went wrong', 'orders');
```

---

## Assets: CSS, Manifest, JS

Pair does not force a SPA framework. Instead, you can **incrementally** add JS and CSS and print them from your layout.

### `Application::loadCss(string $href): void`

Registers a stylesheet.

```php
$app->loadCss('/assets/app.css');
```

### `Application::loadManifest(string $href): void`

Registers a manifest.

```php
$app->loadManifest('/manifest.webmanifest');
```

### `Application::loadScript(string $src, bool $defer = false, bool $async = false, array $attribs = []): void`

Registers an external script with optional attributes.

Supported attributes include:

- `type` (only valid JS MIME types)
- `integrity`
- `crossorigin`
- `charset`

```php
$app->loadScript('/assets/app.js', defer: true);

$app->loadScript(
    'https://cdn.jsdelivr.net/npm/alpinejs',
    defer: true,
    attribs: ['crossorigin' => 'anonymous']
);
```

### `Application::addScript(string $script): void`

Queues plain JavaScript source code to be printed at the end of the page.

```php
$app->addScript("console.log('hello from Pair');");
```

### `Application::loadSkeletonAssets(string $assetsPath = '/assets'): void`

Registers `pair-skeleton.css` and deferred `PairSkeleton.js` once for the given
public path. Call it when preparing a page with [a loading skeleton](PairUI.js#skeletons-for-an-area).
Pass the same public path application templates use for their copied Pair assets.
This method is available from Pair 4.4.8. In 4.4.7, load the CSS
and deferred script explicitly. The 4.4.7 `loadPwaScripts()` bundle loads the
script, so PWA pages only need to add the stylesheet.

### `Application::loadPwaScripts(string $assetsPath = '/assets', bool $includePairUi = false, bool $includePairPush = false, bool $includePairPasskey = false): void`

Registers the default Pair PWA asset bundle.

```php
$app->loadPwaScripts(
    assetsPath: '/assets',
    includePairUi: true,
    includePairPush: true,
    includePairPasskey: true
);
```

### `Application::styles(): string`

Returns the `<link>` tags for registered stylesheets and manifests.

Call it from your layout template, inside `<head>`:

```php
// layout.php
$app = \Pair\Core\Application::getInstance();
?>
<!doctype html>
<html lang="<?= htmlspecialchars($app->langCode) ?>">
<head>
    <meta charset="utf-8">
    <?= $app->styles(); ?>
</head>
```

### `Application::scripts(): string`

Returns the `<script>` tags for registered scripts and queued inline script content.

Call it from your layout template before `</body>`:

```php
// layout.php
?>
    <?= $app->scripts(); ?>
</body>
</html>
```

`scripts()` also injects the JS required to render queued modals and toasts on `DOMContentLoaded`.

## Quick reference (high-use methods)

Boot/runtime:

* `getInstance(): Application`
* `run(): void`
* `configureNativeSessionCookie(): void`
* `initializeController(): void`
* `renderTemplate(): void`
* `headless(bool $on = true): static`
* `isCli(): bool`
* `getEnvironment(): string`
* `setApiModules(array|string $modules): void`

Navigation/session:

* `redirect(?string $url = null, bool $externalUrl = false): void`
* `setUserClass(string $class): void`
* `setCurrentUser(User $user): void`
* `guestModule(string $moduleName, array $allowedActions = []): void`

UI notifications:

* `toast(...)`, `toastError(...)`
* `toastRedirect(...)`, `toastErrorRedirect(...)`
* `modal(...)`, `persistentModal(...)`

State and caching:

* `setState(...)`, `getState(...)`, `unsetState(...)`
* `setPersistentState(...)`, `getPersistentState(...)`, `unsetPersistentState(...)`
* `putActiveRecordCache(...)`, `getActiveRecordCache(...)`

Assets/layout helpers:

* `loadCss(...)`, `loadScript(...)`, `loadManifest(...)`, `loadPwaScripts(...)`
* `styles(): string`, `scripts(): string`
* `pageTitle(...)`, `pageHeading(...)`, `menuUrl(...)`

## End-to-end pattern: POST/Redirect/GET with flash state

```php
$app = \Pair\Core\Application::getInstance();

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $payload = ['email' => trim($_POST['email'] ?? '')];

    if (!filter_var($payload['email'], FILTER_VALIDATE_EMAIL)) {
        $app->setPersistentState('signup.errors', ['Invalid email']);
        $app->setPersistentState('signup.old', $payload);
        $app->toastErrorRedirect('Validation error', 'Check your input', 'user/signup');
        return;
    }

    $app->toastRedirect('Account created', 'Welcome', 'user/login');
    return;
}
```

## End-to-end pattern: headless CLI script

After loading Composer and configuring the application, enable headless execution for a maintenance command:

```php
$app = \Pair\Core\Application::getInstance()->headless();

if (\Pair\Core\Application::isCli()) {
    // run maintenance task without HTML/session output
    (new CleanupService())->run();
}
```

On CLI, Pair defines `BASE_HREF` and `URL_PATH` as `null`. Commands that generate public links must obtain and validate their base URL through application-owned configuration. Pair does not consume `APP_URL` or provide an `Application::absoluteUrl()` method.

---

## Menu and page metadata

### `Application::pageTitle(string $title): void`

Sets the page title (browser tab).

```php
$app->pageTitle('Orders');
```

### `Application::pageHeading(string $heading): void`

Sets the page heading text (typically shown inside the layout).

```php
$app->pageHeading('Orders');
```

### `Application::menuUrl(string $url): void`

Sets the currently selected menu item URL (useful for nav highlighting).

```php
$app->menuUrl('orders');
```

---

## Redirects

### `Application::redirect(?string $url = null, bool $externalUrl = false): void`

Redirects the client.

- If `$url` is `null`, Pair redirects to the current module.
- If `$externalUrl` is `true`, Pair redirects to the provided URL as-is.
- Otherwise Pair redirects internally using `BASE_HREF . $url`.
- If the current router page is `> 1`, Pair appends `/page-N`.

Before redirecting, Pair also persists any queued modal/toasts for the next request.

```php
// internal redirect
$app->redirect('orders');

// external redirect
$app->redirect('https://example.com', externalUrl: true);
```

### `Application::redirectToUserDefault(): void`

Redirects the current user to their default landing page. If no user is logged in, it redirects to `user/login`.

```php
$app->redirectToUserDefault();
```

---

## API modules and guest modules

### Expired web sessions

For protected web pages, browser navigations redirect to the login page when the session is missing or expired. Explicit Fetch Metadata (`Sec-Fetch-Mode: navigate` or `Sec-Fetch-Dest: document`, `iframe`, or `frame`) takes precedence over AJAX and JSON headers, so a document navigation does not display the raw session error JSON.

Background requests still receive HTTP `401` with `X-Pair-Auth-Expired: 1`, `Cache-Control: no-store`, and the existing `AUTH_SESSION_EXPIRED` payload containing `loginUrl` and `redirectUrl`. Explicit background requests (`Sec-Fetch-Dest: empty`, `X-Requested-With: XMLHttpRequest` or `PairRouter`) and JSON request bodies keep this data response even when they accept HTML.

When Fetch Metadata and explicit data-request signals are absent, Pair compares the quality weights in `Accept` for HTML/XHTML and JSON/Problem Details. HTML wins a tie, so a browser accepting both formats redirects to login; JSON receives the `401` response only when its weight is higher. A media type with `q=0` is excluded.

This classification applies to web-session handling. API modules and explicit headless requests keep their authentication and JSON response contracts.

### `Application::setApiModules(array|string $modules): void`

Defines which module names are treated as API endpoints. Default is `['api']`.

```php
$app->setApiModules(['api', 'webhooks']);
```

During API bootstrap Pair now resolves authentication in this order:

1. legacy route/query `sid` or the safer `X-Pair-Session` header
2. Bearer access tokens backed by [`ApiToken`](ApiToken)
3. legacy [`OAuth2Token`](OAuth2Token) bearer validation

Mobile auth operations under `auth/login`, `auth/register`, and `auth/refresh` are bearer-token flows and do not create PHP session cookies. `auth/logout` still destroys the current web session when one is present and also lets [ApiController](ApiController) revoke the current `ApiToken`.

Invalid random Bearer-token attempts are rate-limited by client IP through [RateLimiter](RateLimiter) when `PAIR_API_RATE_LIMIT_ENABLED=true`, so the old fixed sleep is no longer used.

### `Application::guestModule(string $moduleName, array $allowedActions = []): void`

Registers guest-access rules for unauthenticated web requests.

Important: in the current code, the access check matches both the module and an explicit allow-list of actions. Pass the actions you want to expose; an empty array is not treated as a wildcard.

```php
// allow only selected public actions
$app->guestModule('public', ['status', 'ping']);

// explicit oauth2 actions
$app->guestModule('oauth2', ['login', 'callback', 'refresh']);
```

---

## ActiveRecord cache

The Application cache stores ActiveRecord instances to avoid re-loading the same object multiple times in the same request.

### `Application::getActiveRecordCache(string $class, int|string $id): ?ActiveRecord`

Returns the cached object (or `null`).

```php
$user = $app->getActiveRecordCache(\Pair\Models\User::class, 123);
```

### `Application::putActiveRecordCache(string $class, ActiveRecord $object): void`

Stores an object into the cache (only for single-column primary keys).

```php
$app->putActiveRecordCache(\Pair\Models\User::class, $user);
```

---

## Widgets

### `Application::printWidget(string $name): void`

Renders and prints a [`Widget`](Widget) by name.

```php
$app->printWidget('LogBar');
```

---

## Magic properties and template variables

### `Application::__set(string $name, mixed $value): void`

When `$name` matches an Application property, it sets it. Otherwise it stores the value into layout variables (`$this->vars`) to be consumed by templates.

```php
$app->pageContent = '<p>Hello</p>'; // sets a real property
$app->myVar = 123;                  // assigns a template variable
```

### `Application::__get(string $name): mixed`

Reads template variables first, then a whitelist of Application properties. Returns `null` if the requested key is unknown.

It also supports a special property:

- `langCode` – current language code from `Translator` (useful for `<html lang="...">`)

```php
$lang = $app->langCode;        // e.g. "en"
$title = $app->pageTitle;      // property
$value = $app->myVar;          // template variable
```
