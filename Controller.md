# Pair framework: Controller

`Pair\Core\Controller` is the base class for Pair MVC controllers.

It orchestrates:

* model loading
* view resolution
* request-to-action wiring
* common error/redirect flows

Controllers should stay thin and delegate business logic to models/services.

## Constructor lifecycle

```php
final public function __construct()
```

Execution flow:

1. injects `Application`, `Router`, `Translator` singletons
2. resolves controller name (class name without `Controller` suffix)
3. resolves module path from reflection
4. sets translator module name
5. loads default model from `model.php` as `<Name>Model` if `$model` not already set
6. calls `_init()` hook
7. if not headless and view not set, loads default action view (`router->action` or `default`)

Because constructor is `final`, custom bootstrap belongs in `_init()`.

## Conventions

Given `OrdersController`:

* module folder: `modules/orders/`
* default model file: `modules/orders/model.php`
* default model class: `OrdersModel`
* view file for action `edit`: `modules/orders/viewEdit.php`
* view class for action `edit`: `OrdersViewEdit`

## Core methods

### `_init(): void`

Optional hook for setup: guards, action mapping, defaults.

### `setView(string $viewName): void`

Loads and assigns a view by name.

Internal behavior:

* tries `view<ViewName>.php`
* if missing, falls back to `viewDefault.php`
* throws `AppException` if view file or class cannot be loaded

### `renderView(): void`

Validates that current view extends `Pair\Core\View`, then calls `display()`.

### `getView(): ?View`

Returns current view instance.

### `loadModel(string $modelName): void`

Loads custom model from `<modulePath>/<modelName>.php`, class `<ControllerName><Ucfirst(modelName)>`.

Example: in `OrdersController`, `loadModel('exportModel')` expects class `OrdersExportModel`.

### `loadModelForActions(string $modelName, array $actions): void`

Conditionally swaps model only for specified actions.

### `getState(string $name): mixed`

Proxy to `Application::getState()`.

### `lang(string $key, string|array|null $vars = null): string`

Translation proxy (`Translator::do(...)`), useful for AJAX/API messages.

## Access and error helpers

### `accessDenied(?string $message = null): void`

Protected shortcut: shows error toast and redirects to module root (`strtolower($this->name)`).

### `getObjectRequestedById(string $class): ?ActiveRecord`

Protected helper for route-driven loading:

* reads `Router::get(0)` as item id
* instantiates object `new $class($itemId)`
* ensures object is loaded (`isLoaded()`)
* throws translated exception when missing/invalid

### `raiseError(ActiveRecord $object): void`

Protected helper:

* reads object errors via `getErrors()`
* composes user-facing error text
* logs internal error context
* throws exception with message

### `redirectWithError(string $message, ?string $url = null): void`

Public shortcut: `toastError(...)` + `redirect(...)`.

## Example: action with ID loading + PRG

```php
class OrdersController extends \Pair\Core\Controller {

    public function editAction(): void
    {
        try {
            $order = $this->getObjectRequestedById(\App\Orm\Order::class);

            if ($_SERVER['REQUEST_METHOD'] === 'POST') {
                $order->note = trim($_POST['note'] ?? '');

                if ($order->store()) {
                    $this->toastRedirect('Saved', 'Order updated', 'orders/list');
                    return;
                }

                $this->raiseError($order);
            }

            $this->order = $order;
            $this->setView('edit');
        } catch (\Throwable $e) {
            $this->redirectWithError($e->getMessage(), 'orders/list');
        }
    }
}
```

## Example: action-specific model

```php
protected function _init(): void
{
    $this->loadModelForActions('exportModel', ['exportCsv', 'exportXlsx']);
}
```

## Notes and caveats

* Default model load in constructor directly includes `model.php`; keep module structure coherent.
* `setView(...)` caches by class name and avoids reloading the same view class.
* In headless mode (`$app->headless = true`), default view autoload is skipped.

See also: [Model](Model), [View](View), [Router](Router), [Application](Application), [Translator](Translator), [ActiveRecord](ActiveRecord).
