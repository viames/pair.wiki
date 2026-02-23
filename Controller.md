# Pair framework: Controller class

`Pair\Core\Controller` is the base class for MVC modules.

It wires the request lifecycle and provides thin-controller helpers to coordinate model, view, and app services.

## What happens in `__construct()`

`__construct()` is `final` and handles framework bootstrap for the module:

1. gets singleton objects (`Application`, `Router`, `Translator`)
2. resolves controller name and module path
3. sets translator module name
4. auto-loads default model (`model.php` -> `<Name>Model`) if not already set
5. calls `_init()` hook
6. auto-loads default view from router action (or `default`) when not headless

Because constructor is final, put custom startup logic in `_init()`.

## Naming conventions

Given `PersonsController`:

* module folder: `modules/persons/`
* default model file: `modules/persons/model.php`
* default model class: `PersonsModel`
* view file: `modules/persons/viewEdit.php`
* view class: `PersonsViewEdit`
* action method: `editAction()`

## Minimal controller example

```php
<?php

class PersonsController extends Pair\Core\Controller {

    protected function _init(): void
    {
        // module-level setup
    }

    public function listAction(): void
    {
        // use default viewList.php
    }

    public function editAction(): void
    {
        $this->setView('edit');
    }

}
```

## Practical action example (edit flow)

```php
<?php

class PersonsController extends Pair\Core\Controller {

    public function editAction(): void
    {
        try {
            $person = $this->getObjectRequestedById(Person::class); // reads Router::get(0)

            if ($_SERVER['REQUEST_METHOD'] === 'POST') {
                $person->name = trim($_POST['name'] ?? '');

                if ($person->save()) {
                    $this->toastRedirect('Saved', 'Person updated', 'persons/list');
                    return;
                }

                $this->raiseError($person);
            }

            $this->person = $person; // available in view/layout vars
            $this->setView('edit');
        } catch (\Throwable $e) {
            $this->redirectWithError($e->getMessage(), 'persons/list');
        }
    }

}
```

## Core methods

### `_init(): void`

Optional hook executed once during construction.

Use it for permissions, breadcrumbs, defaults, middleware-like checks.

### `setView(string $viewName): void`

Loads `view<ViewName>.php` and assigns the view object.

If specific view file is missing, Pair falls back to `viewDefault.php` before raising an exception.

Example:

```php
public function detailsAction(): void
{
    $this->setView('details');
}
```

### `renderView(): void`

Renders the current view (`$this->view->display()`).

### `loadModel(string $modelName): void`

Loads custom model file from current module and assigns it as current model.

Example:

```php
$this->loadModel('stats'); // modules/<module>/stats.php
```

### `loadModelForActions(string $modelName, array $actions): void`

Loads a specific model only for selected actions.

Example:

```php
protected function _init(): void
{
    $this->loadModelForActions('exportModel', ['exportCsv', 'exportPdf']);
}
```

### `getView(): ?View`

Returns current view instance.

### `getState(string $name): mixed`

Proxy to `Application::getState()`.

### `lang(string $key, string|array|null $vars = null): string`

Proxy for translated strings (`Translator::do`), useful in AJAX/API-like responses.

### `accessDenied(?string $message = null): void`

Queues error toast and redirects to module root.

Example:

```php
if (!$this->app->currentUser?->isAdmin()) {
    $this->accessDenied();
    return;
}
```

### `getObjectRequestedById(string $class): ?ActiveRecord`

Reads first route parameter as record ID and loads object.

Throws if ID is missing or invalid.

Example route: `/persons/edit/42` -> `Router::get(0)` equals `42`.

## Error helpers

### `raiseError(ActiveRecord $object): void`

Builds user-facing message from object validation errors and logs internal error context.

### `redirectWithError(string $message, ?string $url = null): void`

Shortcut for toast error + redirect.

## Useful inherited helpers (via traits)

Controllers include `AppTrait` and `LogTrait`, so you can directly call common app helpers such as:

* `redirect(...)`
* `toast(...)`, `toastError(...)`, `toastRedirect(...)`
* `modal(...)`
* `addCss(...)`, `addScriptFile(...)`
* logging helpers (`debug`, `info`, `error`, ...)

## Practical guidance

Keep controller methods thin:

* read inputs from `Router` / request
* validate permission/state
* delegate business logic to model/service classes
* select view or redirect

Avoid heavy data logic in controller actions.

See also: [Model](Model), [View](View), [Router](Router), [Application](Application).

## Quick reference (controller workflow)

* `_init()` for module bootstrap, guards, defaults.
* `loadModel()` / `loadModelForActions()` for action-specific model switching.
* `setView()` to select non-default layout/view class.
* `renderView()` to explicitly render the active view.
* `getObjectRequestedById()` for route-driven entity loading.
* `raiseError()` / `redirectWithError()` for validation + UX error flow.
* `lang()` / `getState()` convenience proxies.

## End-to-end pattern: guard + load + PRG

```php
class OrdersController extends \Pair\Core\Controller {

    protected function _init(): void
    {
        if (!$this->app->currentUser) {
            $this->redirectWithError('Please login first', 'user/login');
        }
    }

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

## Action-level model specialization

```php
protected function _init(): void
{
    $this->loadModelForActions('exportModel', ['exportCsv', 'exportXlsx']);
}
```
