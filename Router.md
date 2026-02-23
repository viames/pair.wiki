# Pair framework: Router class

`Pair\Core\Router` parses the request URL and resolves:

* module
* action
* path params
* query params
* special tokens (`order-*`, `page-*`, `noLog`)

It also supports custom routes from `routes.php`.

## Standard pattern

Default route structure:

`/module/action/param1/param2/...`

Example:

`/persons/edit/42`

* module: `persons`
* action: `edit`
* first param (`Router::get(0)`): `42`

Controller mapping example:

```php
class PersonsController extends Pair\Core\Controller {

    public function editAction(): void
    {
        $id = Pair\Core\Router::get(0);
        // ...
    }

}
```

## Getting router data

```php
use Pair\Core\Router;

$router = Router::getInstance();

$module = $router->module;
$action = $router->action;
$id = Router::get(0);
$status = Router::get('status'); // from query string
```

`Router::get()` and `$router->getParam()` are equivalent accessors.

You can also read through magic properties:

```php
$module = Router::getInstance()->module;
$action = Router::getInstance()->action;
```

## Query-string parsing

If URL is:

`/persons/list?status=active&year=2026`

Router stores:

* `status` => `active`
* `year` => `2026`

So you can read:

```php
$status = Router::get('status');
$year = Router::get('year');
```

## Special URL tokens

After `/module/action`, Router recognizes:

* `order-N` -> sets ordering value (`$router->order`)
* `page-N` -> sets current page (`$router->getPage()`)
* `noLog` -> disables AJAX log output (`$router->sendLog() === false`)

Example:

`/persons/list/order-2/page-3/noLog`

## Pagination persistence

`getPage()` persists current page in cookie (scoped by module+action) and defaults to `1`.

You can reset it:

```php
Router::getInstance()->resetPage();
```

Fallback helper when current page becomes invalid after data changes:

```php
Router::exceedingPaginationFallback();
```

## Building URLs

```php
$router = Router::getInstance();
$url = $router->getUrl();
$orderUrl = $router->getOrderUrl(2);
$pageUrl = $router->getPageUrl(4);
```

`getUrl()` includes:

* module/action
* indexed params
* `/order-*`
* `/page-*`
* query-string params

Detailed example:

```php
$router = Router::getInstance();
$router->setParam(0, '42');
$router->setParam('status', 'active');
$router->setOrder(2);
$router->setPage(3);

echo $router->getUrl();
// persons/edit/42/order-2/page-3?status=active
```

## Custom routes

Pair loads custom routes from:

* `APPLICATION_PATH/routes.php`
* `modules/<module>/routes.php`

Register routes with:

```php
use Pair\Core\Router;

Router::addRoute('/modifyPerson', 'edit');
```

Root shortcut with explicit module:

```php
Router::addRoute('/login', 'login', 'user');
```

With named placeholders:

```php
Router::addRoute('/article/:slug', 'show');
```

With regex placeholders:

```php
Router::addRoute('/invoice/:id([0-9]+)', 'detail');
```

When placeholders are matched, Router stores values into named vars (`slug`, `id`) so `Router::get('id')` works.

Example:

```php
// URL: /invoice/1001
$invoiceId = Router::get('id'); // "1001"
```

## Route matching notes

* custom routes are checked before standard parsing
* module-level routes are prefixed with module path automatically
* URL prefixes `raw/` and `ajax/` are ignored in path matching

Examples that can match the same custom rule:

* `/persons/get/4`
* `/ajax/persons/get/4`
* `/raw/persons/get/4`

## Defaults

You can set fallback module/action when URL is empty:

```php
Router::getInstance()->setDefaults('home', 'default');
```

Get fallback URL:

```php
$defaultUrl = Router::getInstance()->getDefaultUrl(); // "home/default"
```

## Encoding/decoding parameters

Router can store encoded values via `setParam(..., true)` and decode with `get(..., true)`:

```php
$router = Router::getInstance();
$router->setParam('stateToken', 'filters:year=2026;status=active', true);

$stateToken = Router::get('stateToken', true);
```

See also: [Controller](Controller), [View](View), [Application](Application), [index.php](index).

## Quick reference (high-use methods)

Read route context:

* `Router::get(int|string $paramIdx, bool $decode = false): ?string`
* `getParam(int|string $paramIdx, bool $decode = false): ?string`
* `getAction(): ?string`
* `getPage(): int`
* `sendLog(): bool`

Write/update route context:

* `setModule(string $moduleName): void`
* `setAction(?string $action): void`
* `setParam(mixed $paramIdx, string $value, bool $encode = false): void`
* `setOrder(int $order): void`
* `setPage(int $number): void`
* `resetParams(): void`
* `resetPage(): void`

Route config and URLs:

* `addRoute(string $path, string $action, ?string $module = null, ?bool $raw = false)`
* `setDefaults(string $module, string $action): void`
* `getDefaultUrl(): string`
* `getUrl(): string`
* `getOrderUrl(?int $val = null): string`
* `getPageUrl(?int $page = null): string`

## End-to-end pattern: list page with stable URL state

```php
$router = \Pair\Core\Router::getInstance();

// /orders/list/order-2/page-3?status=paid
$status = \Pair\Core\Router::get('status') ?? 'all';
$order = $router->order ?? 0;
$page = $router->getPage();

// build URL for "next page, same filters/order"
$nextPageUrl = $router->getPageUrl($page + 1);
```

## End-to-end pattern: custom route with named placeholder

`routes.php`:

```php
\Pair\Core\Router::addRoute('/invoice/:id([0-9]+)', 'detail', 'billing');
```

Controller:

```php
public function detailAction(): void
{
    $invoiceId = (int)\Pair\Core\Router::get('id');
    // load invoice...
}
```
