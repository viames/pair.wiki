# Pair framework: Router class

The `Router` class is responsible for parsing the current request URL and exposing:

- the **module** name (`$router->module`);
- the **action** name (`$router->action`);
- additional **parameters** (both *path parameters* and *query-string parameters*);
- pagination and ordering hints (`page-N`, `order-N`).

Pair URLs are designed to be **simple and SEO-friendly**.

---

## Standard routes

Pair uses this default pattern:

```
/module/action/param_1/param_2/...
```

Where:

- `module` maps to a module folder: `modules/<module>/`
- `action` maps to a controller method: `<action>Action()`

Example request:

```
/persons/listAll
```

Pair will call `listAllAction()` on `PersonsController`:

```php
<?php

class PersonsController extends Pair\Core\Controller {

    public function listAllAction()
    {
        // ...
    }

}
```

If the action method does not exist, Pair will show a “resource not found” error to the connected user.

---

## Reading route data

Get the router instance:

```php
use Pair\Core\Router;

$router = Router::getInstance();
```

### Module and action

Module and action are available as properties through magic getter:

```php
echo $router->module; // e.g. "persons"
echo $router->action; // e.g. "edit"
```

### Path parameters

Parameters after `/module/action` are stored in the router and can be read by position:

```php
// URL: /persons/edit/3/24

echo $router->getParam(0); // "3"
echo $router->getParam(1); // "24"
```

Or statically:

```php
echo Router::get(0);
echo Router::get(1);
```

---

## Query-string parameters (CGI)

If the URL contains a query string, Pair parses it and stores every `key=value` as router parameters.

Example:

```
/persons/listAll?status=active&year=2026
```

Read them by key:

```php
echo Router::get('status'); // "active"
echo Router::get('year');   // "2026"
```

> Query-string parameters are stored in the same internal bag as path parameters, but their keys are strings.

---

## Special path tokens: ordering, pagination, and logging

After the action segment, Router recognizes some special tokens.

### Ordering (`order-N`)

If Router finds a token like:

```
/persons/listAll/order-2
```

it stores the order value (`2`) into `$router->order`.

This is typically used by the View helper `sortable()` (see the `View` documentation) together with `Model::getOrderLimitSql()`.

### Pagination (`page-N`)

If Router finds a token like:

```
/persons/listAll/page-3
```

it stores the page number (`3`) and persists it in a cookie (per module + action).

Read the current page:

```php
$page = $router->getPage(); // int, default 1
```

### Disable logging (`noLog`)

If a token equals `noLog`, Router disables “log display” for the request:

```
/persons/get/4/noLog
```

Check it:

```php
if (!Router::getInstance()->sendLog()) {
    // avoid printing log widgets for this request
}
```

This is commonly used for AJAX endpoints that should not render any UI.

---

## Building URLs

Router can build internal URLs as `module/action/...` strings (without `BASE_HREF`).

### `Router::getInstance()->getUrl()`

Builds a URL from the current router state:

- includes numeric path params (`$vars` with integer keys)
- adds `/order-N` when order is set
- adds `/page-N` when page is set
- appends query-string when string-key params exist

Example:

```php
$router = Router::getInstance();

$router->setParam(0, '10');      // /.../10
$router->setParam('status', '1'); // ?status=1

echo $router->getUrl();
// persons/listAll/10?status=1
```

### `Router::getOrderUrl(?int $val = null)`

Returns the current URL with a different `order` value.

```php
echo $router->getOrderUrl(2); // .../order-2
echo $router->getOrderUrl(0); // removes ordering token (null/0)
```

### `Router::getPageUrl(?int $page = null)`

Returns the current URL with a different `page` value.

```php
echo $router->getPageUrl(1); // .../page-1 (or omitted depending on state)
```

### `__toString()`

Casting the Router to string returns `module/action` plus raw `vars` joined by `/`.

> Note: `__toString()` does **not** append `order-N`, `page-N`, or query-string parameters.  
> Use `getUrl()` when you need the full URL.

---

## Encoding / decoding parameter values

Router can store “encoded” values that are safe to keep in the URL and then decode them back.

### `setParam(..., $encode = true)` + `get(..., $decode = true)`

```php
$router = Router::getInstance();

// store an encoded value
$router->setParam('filters', ['year' => 2026, 'status' => 'active'], true);

// read it back (decoded)
$filters = Router::get('filters', true);
```

Use this when you want to keep structured values in a single parameter without worrying about unsafe characters.

---

## Custom routes

Pair supports custom, human-friendly routes through `Router::addRoute()`.

Custom routes can be defined in:

1. a root file: `APPLICATION_PATH/routes.php`
2. a module file: `modules/<module>/routes.php` (loaded after module detection)

### Basic custom action name

Inside `modules/persons/routes.php`:

```php
<?php

use Pair\Core\Router;

// /persons/modifyPerson  -> action "edit"
Router::addRoute('/modifyPerson', 'edit');
```

Calling:

```
/persons/modifyPerson
```

invokes `editAction()`.

> The route path must start with `/`. If you omit it, Router will add it automatically.

### Named parameters (`:paramName`)

```php
Router::addRoute('/modifyPerson/:personId', 'edit');
```

Calling:

```
/persons/modifyPerson/33
```

then:

```php
echo Router::get('personId'); // "33"
```

### Regex-constrained parameters (`:name(regex)`)

```php
// Accept only digits in :id
Router::addRoute('/editPerson/:id([0-9]+)', 'edit');
```

Valid:

- `/persons/editPerson/123`

Invalid:

- `/persons/editPerson/12a`
- `/persons/editPerson/` (missing)

This lets you create multiple routes sharing a prefix while still being unambiguous.

---

## Root routes (module-less shortcuts)

Root `routes.php` (in `APPLICATION_PATH`) is evaluated **before** the module is defined.
This allows “shortcut” URLs like `/login`, `/logout`, `/dashboard`, etc.

Example `APPLICATION_PATH/routes.php`:

```php
<?php

use Pair\Core\Router;

// /login -> module "user", action "login"
Router::addRoute('/login', 'login', 'user');
```

Now:

- `/login` resolves to `user/login`

---

## `/ajax` and `/raw` prefixes

Pair historically supported special prefixes:

- `/ajax/...`
- `/raw/...`

In the current Router implementation, those prefixes are mainly supported for **custom route matching**, because route matching strips them while comparing paths.

Practical rule:

- If you use `/ajax/...` or `/raw/...`, prefer defining the route with an explicit `$module` in `addRoute()`, so Router can still correctly resolve the module.

Example:

```php
// routes.php
Router::addRoute('/persons/get/:id([0-9]+)', 'get', 'persons');
```

This will match both:

- `/persons/get/4`
- `/ajax/persons/get/4`
- `/raw/persons/get/4`

---

## Pagination persistence and fallback

### Persistent page cookie

`getPage()` reads the current page in this order:

1. `$router->page` (when set during current request)
2. cookie for `<module + action>` (30 days)
3. `1`

`setPage()` stores the page in the cookie automatically.

`resetPage()` clears that cookie and resets page to `1`.

### `Router::exceedingPaginationFallback()`

When the current page becomes invalid (e.g. deleting the last item on the last page), you can force a safe fallback:

```php
use Pair\Core\Router;

Router::exceedingPaginationFallback();
```

If the current page is `> 1`, Pair resets the page and redirects to the first page URL.

---

## Method reference

### `Router::getInstance(): Router`

Returns the router singleton.

### `Router::get(int|string $paramIdx, bool $decode = false): ?string`

Reads a parameter (by position or by key) from the current router instance.

### `Router::parseRoutes(): void`

Parses the current request URL and applies:

1. query-string parsing (`?a=b`)
2. root routes (`APPLICATION_PATH/routes.php`)
3. module detection (`MODULE_PATH`)
4. module routes (`modules/<module>/routes.php`)
5. standard routing fallback

> Usually called by `Application` during boot.

### `Router::getParam(int|string $paramIdx, bool $decode = false): ?string`

Instance variant of `Router::get()`.

### `Router::setParam(mixed $paramIdx, string $value, bool $encode = false): void`

Sets a parameter by index or key. If `$encode=true`, value is encoded for URL safety.

### `Router::resetParams(): void`

Clears all parameters.

### `Router::getPage(): int`  
### `Router::setPage(int $number): void`  
### `Router::resetPage(): void`

Pagination helpers with cookie persistence.

### `Router::setOrder(int $order): void`

Sets the order number used to build `/order-N`.

### `Router::setModule(string $moduleName): void`

Sets the module and defines `MODULE_PATH` (only once).

### `Router::setAction(?string $action): void`  
### `Router::getAction(): ?string`

Action setters/getters.

### `Router::setDefaults(string $module, string $action): void`  
### `Router::getDefaultUrl(): string`

Stores and returns a default URL (useful for “user default landing page” logic).

### `Router::addRoute(string $path, string $action, ?string $module = null, ?bool $raw = false): void`

Registers a custom route.  
`$raw` is currently reserved (kept for compatibility).

### `Router::getUrl(): string`  
### `Router::getOrderUrl(?int $val = null): string`  
### `Router::getPageUrl(?int $page = null): string`

URL builders.

### `Router::sendLog(): bool`

Returns whether this request should display log UI (can be disabled by `/noLog` token).

---

## Notes

- Router stores all parameters (path and query-string) in one internal bag.
- For sorting and pagination, Pair uses simple path tokens (`order-N`, `page-N`) instead of query-string parameters.
- Prefer custom routes for “pretty URLs” and for shortcut URLs like `/login`.
