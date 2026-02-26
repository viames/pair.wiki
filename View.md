# Pair framework: View class

The `View` class is the base abstract class that manages the **HTML layout layer** in Pair modules.

A Pair view is responsible for:

- preparing data via a **Model**;
- assigning variables to the layout (`assign()`);
- rendering a **layout file** (`layouts/*.php`);
- providing common helpers for translation, pagination and sorting.

In Pair, a view is usually used together with a module **Controller** and **Model**:
- the controller orchestrates the request;
- the model contains business logic and DB access;
- the view renders the final HTML.

---

## Naming convention and layout resolution

Pair determines the module name and the default layout from the View class name.

### Module name

The module name is the part **before** `View` in the class name, lowercased.

Example:

- `UsersViewDefault` → module name: `users`

The module public URL becomes:

- `modules/users`

### Default layout name

The layout name is the part **after** `View` in the class name, with the first letter lowercased.

Example:

- `UsersViewDefault` → layout: `default`
- `OrdersViewList` → layout: `list`

### Layout file path

Layout files are expected inside the module folder in:

- `layouts/<layout>.php`

The file path is resolved as:

```
<modulePath>/<scriptPath>/<layout>.php
```

Where:
- `modulePath` is detected by reflection (folder of the view file);
- `scriptPath` defaults to `layouts/`;
- `layout` is computed from the class name or passed to `display()`.

---

## Lifecycle

### 1) Construction

A view is created by passing a `Model` instance:

```php
$view = new UsersViewDefault($model);
```

At construction time Pair automatically:

- loads singleton objects:
  - `Application::getInstance()`
  - `Router::getInstance()`
  - `Translator::getInstance()`
- builds `modulePath`, `moduleUrl` and the default `layout`;
- creates a `Pagination` object and attaches it both to the view and the model:
  - `$this->pagination`
  - `$this->model->pagination`
- calls the optional `_init()` hook (exceptions are ignored).

---

### 2) `_init()` hook

```php
protected function _init(): void {}
```

Override `_init()` in child views to run logic before rendering (e.g. set defaults, check permissions, preload shared data).

Example:

```php
protected function _init(): void
{
    $this->assign('pageTitle', 'Users');
}
```

---

### 3) `render()` (required)

```php
abstract protected function render(): void;
```

Every view must implement `render()`.

This is where you:
- read the router state (page, filters, id, order, etc.);
- call the model to fetch data;
- assign variables to the layout using `assign()`.

Example:

```php
protected function render(): void
{
    $users = $this->model->getItems(\App\Orm\User::class);

    $this->assign('users', $users);
    $this->assign('paginationBar', $this->getPaginationBar());
}
```

---

### 4) `display()` (renders and includes the layout)

```php
final public function display(?string $name = null): void
```

`display()` does two things:

1. executes `render()` (inside a try/catch);
2. includes the layout file `layouts/<layout>.php`.

If `$name` is provided, it is used as the layout name; otherwise Pair uses the default layout derived from the class name.

Example:

```php
$view->display();        // uses the default layout
$view->display('edit');  // uses layouts/edit.php
```

If the layout file is missing, a `CriticalException` is thrown.

If `render()` throws, Pair shows a modal error and redirects:
- if layout is not `default` → redirects back (module-level)
- otherwise → redirects to the user default destination

(Modal/redirect helpers are provided by Pair traits used by `View`.)

---

## Assigning variables to layouts

### `assign($name, $val): void`

Adds a variable to the internal layout variables bag.

```php
$this->assign('title', 'Users');
$this->assign('items', $items);
```

In the layout file you can access assigned variables via `$this->title`, `$this->items`, etc.

---

### `__get(string $name): mixed`

When a layout reads `$this->something`:

1. Pair first looks in assigned variables (`assign()`),
2. then in real class properties,
3. otherwise throws `AppException` (`ErrorCodes::PROPERTY_NOT_FOUND`).

This makes layouts predictable and helps detect typos early.

---

### `__set(string $name, mixed $value): void`

Sets a property on the view at runtime.

This can be used to inject extra data without creating explicit setters.

```php
$this->customFlag = true;
```

---

### `__call($name, $arguments): void`

If a layout or controller calls a missing method, an `AppException` is thrown (`ErrorCodes::METHOD_NOT_FOUND`).

---

## Session state helpers

Pair uses session “state variables” through the `Application` object.

### `setState($name, $value): void`

```php
$this->setState('filters.users.search', 'john');
```

### `getState($name): mixed`

```php
$search = $this->getState('filters.users.search');
```

> Use these when you want filters and UI preferences to persist across requests.

---

## Translation helpers

Views provide shortcuts for translated strings.

### `lang(string $key, string|array|null $vars = null, bool $warning = true): string`

Returns a translated string.

```php
$title = $this->lang('USERS');
$title = $this->lang('WELCOME_USER', ['name' => 'Marino']);
```

### `_(string $key, $vars = null): void`

Prints a translated string directly.

```php
$this->_('SAVE');
```

---

## Loading an object by id from the URL

### `getObjectRequestedById(string $class, ?int $pos = null): ?ActiveRecord`

This helper reads an item id from the URL using `Router::get()` and returns a loaded `ActiveRecord` instance.

- If the id is missing → throws `AppException` (`ErrorCodes::RECORD_NOT_FOUND`)
- If the record is not found → throws `AppException` (`ErrorCodes::RECORD_NOT_FOUND`)

Example (edit page):

```php
protected function render(): void
{
    $user = $this->getObjectRequestedById(\App\Orm\User::class);

    $this->assign('user', $user);
}
```

If you need the id from a different router position, pass `$pos`:

```php
$user = $this->getObjectRequestedById(\App\Orm\User::class, 1);
```

---

## Pagination helpers

Each view owns a `Pagination` object (`$this->pagination`) created in the constructor.
The same object is also injected into the model (`$this->model->pagination`).

### `getPaginationBar(): string`

Returns the rendered pagination bar HTML.

If `pagination->count` is `null`, the logger emits a warning (because total count is needed to paginate properly).

Typical pattern:

```php
$items = $this->model->getItems(\App\Orm\User::class);
$this->pagination->count = $this->model->countItems(\App\Orm\User::class);

$this->assign('items', $items);
```

Then in layout:

```php
<?php if ($this->mustUsePagination($this->items)): ?>
    <?= $this->getPaginationBar() ?>
<?php endif; ?>
```

### `printPaginationBar(): void`

Shortcut that prints the pagination bar:

```php
$this->printPaginationBar();
```

### `mustUsePagination(array $itemsToShow): bool`

Returns `true` if pagination should be displayed.  
Pair checks:

- number of items shown is at least `perPage`, **or**
- current page is greater than 1.

Example:

```php
if ($this->mustUsePagination($this->items)) {
    $this->printPaginationBar();
}
```

---

## “No data” helper

### `noData(?string $customMessage = null): void`

Prints a standardized “No data” message box.

```php
if (!$this->items) {
    $this->noData();
}
```

With a custom message:

```php
$this->noData('No users found for the selected filters.');
```

---

## Sortable table headers

### `sortable(string $title, int $ascOrder, int $descOrder): void`

Prints a column header as a link that toggles sorting direction using `Router::getOrderUrl()`.

Behavior:
- if `$title` is all uppercase, Pair translates it automatically via `lang()`;
- if current order equals `$ascOrder`, an “up arrow” icon is shown and the link switches to `$descOrder`;
- if current order equals `$descOrder`, a “down arrow” icon is shown and the link resets order to `0`;
- otherwise, the link sets order to `$ascOrder`.

Example (in a layout table header):

```php
<th><?php $this->sortable('NAME', 2, 3); ?></th>
<th><?php $this->sortable('EMAIL', 4, 5); ?></th>
```

Then your model can map router order values to SQL order clauses (see `Model::getOrderOptions()` and `Model::getOrderLimitSql()`).

---

## Minimal complete example

### View class

```php
<?php

namespace App\Modules\Users;

use Pair\Core\View;

class UsersViewDefault extends View {

    protected function render(): void
    {
        $items = $this->model->getItems(\App\Orm\User::class);
        $this->pagination->count = $this->model->countItems(\App\Orm\User::class);

        $this->assign('items', $items);
    }

}
```

### Layout file: `layouts/default.php`

```php
<h1><?= $this->lang('USERS') ?></h1>

<?php if (!$this->items): ?>
    <?php $this->noData(); ?>
<?php else: ?>

<table>
    <thead>
        <tr>
            <th><?php $this->sortable('NAME', 2, 3); ?></th>
            <th><?php $this->sortable('EMAIL', 4, 5); ?></th>
        </tr>
    </thead>

    <tbody>
        <?php foreach ($this->items as $user): ?>
            <tr>
                <td><?= htmlspecialchars($user->name) ?></td>
                <td><?= htmlspecialchars($user->email) ?></td>
            </tr>
        <?php endforeach; ?>
    </tbody>
</table>

<?php if ($this->mustUsePagination($this->items)): ?>
    <?= $this->getPaginationBar() ?>
<?php endif; ?>

<?php endif; ?>
```

---

## Quick reference of high-use methods

* `assign($name, $val): void`
* `display(?string $name = null): void`
* `lang(string $key, string|array|null $vars = null, bool $warning = true): string`
* `getPaginationBar(): string`
* `mustUsePagination(array $itemsToShow): bool`
* `sortable(string $title, int $ascOrder, int $descOrder): void`
* `setState($name, $value): void`, `getState($name): mixed`
* `noData(?string $customMessage = null): void`

## Practical pattern: filters + pagination persistence

```php
protected function render(): void
{
    $search = \Pair\Core\Router::get('q') ?? (string)($this->getState('users.q') ?? '');
    $this->setState('users.q', $search);

    $items = $this->model->getItems(\App\Orm\User::class);
    $this->pagination->count = $this->model->countItems(\App\Orm\User::class);

    $this->assign('q', $search);
    $this->assign('items', $items);
}
```

See also: [Controller](Controller), [Model](Model), [Form](Form), [Pagination](Pagination), [TemplateRenderer](TemplateRenderer).
