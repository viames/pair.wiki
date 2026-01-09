# Pair framework: Controller class

The controller, according to the [MVC](https://en.wikipedia.org/wiki/Model–view–controller) paradigm, manages the user input and orchestrates the **Model** and the **View**.

In Pair, a controller should remain **thin**:
- validate the request and permissions;
- decide which view to render;
- delegate business logic and data access to the model.

---

## Naming and file conventions

Pair follows a simple convention that keeps modules predictable.

### Controller class name

A controller class name ends with `Controller`:

- `PersonsController`

Pair derives the **module name** from the class name:

- `PersonsController` → module name: `persons`

### Default model

If you do not explicitly set `$this->model` in your controller, Pair automatically loads:

- `<modulePath>/model.php`
- and expects the class: `<Name>Model`

Example:

- file: `modules/persons/model.php`
- class: `PersonsModel`

This happens during controller construction.

### Views

Views are loaded from the module folder as:

- `<modulePath>/view<Layout>.php`

…and must contain the class:

- `<Name>View<Layout>`

Examples:

- file: `modules/persons/viewDefault.php` → class `PersonsViewDefault`
- file: `modules/persons/viewEdit.php` → class `PersonsViewEdit`

If the requested view file does not exist, Pair falls back to `default`.

---

## Lifecycle (what happens on each request)

When Pair creates the controller instance, it:

1. loads common singletons:
   - `Application::getInstance()`
   - `Router::getInstance()`
   - `Translator::getInstance()`
2. detects controller name and module path (via reflection);
3. sets the translator module name;
4. loads the default model (`model.php`) if not already set;
5. calls `_init()` (your optional hook);
6. if not in headless mode, sets a default view:
   - `action` from the router, or `default`

> `_init()` runs once per request (during construction). It is a good place to configure breadcrumbs, permissions, or defaults.

---

## Actions

Pair controllers expose actions using the `*Action()` naming convention.

Example:

- URL routes to action `edit`
- Pair calls `editAction()`

Inside an action you can:
- change the view using `setView('edit')`;
- load a different model using `loadModel(...)`;
- trigger redirects and UI notifications via `Application` helpers available through `AppTrait`.

---

## Methods reference

### `__construct()`

`final public function __construct()`

Initializes the controller. You should not override it.

Use `_init()` to run custom code at startup.

---

### `__get(string $name): mixed`

Returns the value of a controller property, or `null` if it exists but is not set.

If the property does not exist, it throws an exception with code `ErrorCodes::PROPERTY_NOT_FOUND`.

Example:

```php
$view = $this->view; // returns View|null
```

---

### `__set(string $name, mixed $value): void`

Sets a controller property.

This is mainly used internally (for `$this->view`, `$this->model`) and for simple injections during runtime.

```php
$this->view = null;
$this->model = $customModel;
```

---

### `_init(): void`

`protected function _init(): void {}`

Optional startup hook executed during construction.

Typical usage: breadcrumbs, permissions, module-level settings.

```php
protected function _init(): void
{
    $breadcrumb = \Pair\Html\Breadcrumb::getInstance();
    $breadcrumb->addPath('Persons', 'persons');
}
```

---

### `accessDenied(?string $message = null): void`

Prints a toast notification and redirects to the module default route.

```php
protected function accessDenied(?string $message = null): void
```

It uses:
- title: `ERROR`
- message: your custom message, or `ACCESS_DENIED`
- destination: the current module root (based on the controller name)

Example:

```php
if (!$currentUser->isAdmin()) {
    $this->accessDenied();
}
```

---

### `getObjectRequestedById(string $class): ?ActiveRecord`

Reads the requested ID from the URL (router position `0`), loads the corresponding `ActiveRecord` object, and validates it.

```php
protected function getObjectRequestedById(string $class): ?ActiveRecord
```

Behavior:

- If the ID is missing → throws an exception (`NO_ID_OF_ITEM_TO_EDIT_WAS_PROVIDED`)
- If the record is not found (`isLoaded() === false`) → throws an exception (`ID_OF_ITEM_TO_EDIT_IS_NOT_VALID`)
- Otherwise returns the loaded object

Example:

```php
$user = $this->getObjectRequestedById(\App\Orm\User::class);
```

---

### `getState(string $name): mixed`

Proxy to `Application::getState()`.

```php
final public function getState(string $name): mixed
```

Example:

```php
$filters = $this->getState('filters.users') ?? [];
```

---

### `getView(): ?View`

Returns the current View object assigned to the controller.

```php
final public function getView(): ?View
```

Example:

```php
$view = $this->getView();
```

---

### `lang(string $key, string|array|null $vars = null): string`

Proxy to `Translator::do()`.

This is especially useful for AJAX responses where you need translated strings without going through a view/layout.

```php
public function lang(string $key, string|array|null $vars = null): string
```

Examples:

```php
return $this->lang('SAVED');

return $this->lang('WELCOME_USER', ['name' => 'Marino']);
```

---

### `loadModel(string $modelName): void`

Loads a **custom model** from the module folder and sets it as `$this->model`.

```php
public function loadModel(string $modelName): void
```

Rules:

- file must exist: `<modulePath>/<modelName>.php`
- class name must exist: `<Name><Ucfirst(modelName)>`

Example for `PersonsController`:

```php
// loads modules/persons/admin.php
// expects class PersonsAdmin
$this->loadModel('admin');
```

If the file is not found, it throws an exception.

---

### `loadModelForActions(string $modelName, array $actions): void`

Loads a custom model only for a specific list of actions.

```php
public function loadModelForActions(string $modelName, array $actions): void
```

Example:

```php
// Use PersonsAdmin model only for delete/export actions
$this->loadModelForActions('admin', ['delete', 'export']);
```

---

### `setView(string $viewName): void`

Sets the view name and loads the corresponding view object.

```php
public function setView(string $viewName): void
```

Rules (for `PersonsController`):

- file: `view<ucfirst($viewName)>.php` (fallback to `viewDefault.php`)
- class: `PersonsView<ucfirst($viewName)>`

Example:

```php
$this->setView('edit'); // loads viewEdit.php → PersonsViewEdit
```

Pair avoids reloading the view if the current view is already the requested class.

---

### `renderView(): void`

Validates that the current view is a subclass of `Pair\Core\View` and calls `display()` on it.

```php
public function renderView(): void
```

If the view class is missing or invalid, it throws a `CriticalException`.

Example:

```php
$this->setView('default');
$this->renderView();
```

> In normal Pair flow, `Application` calls `renderView()` for you as part of the MVC pipeline.

---

### `raiseError(ActiveRecord $object): void`

Collects errors from an `ActiveRecord` object, logs an error, and throws an exception containing a user-friendly message.

```php
protected function raiseError(ActiveRecord $object): void
```

Behavior:

- If the object has errors, they are concatenated with newlines.
- Otherwise it uses the translated `ERROR_ON_LAST_REQUEST`.
- It logs an error via `Logger::getInstance()->error(...)`.
- Finally it throws `\Exception($message)`.

Typical usage:

```php
if (!$person->store()) {
    $this->raiseError($person); // throws
}
```

---

### `redirectWithError(string $message, ?string $url = null): void`

Shortcut that queues an error toast and redirects.

```php
public function redirectWithError(string $message, ?string $url = null): void
```

Example:

```php
$this->redirectWithError($this->lang('ERROR_ON_LAST_REQUEST'), 'persons');
```

---

## Example: essential CRUD controller

Below is an essential controller that performs CRUD operations for a `Person` object (which inherits from `ActiveRecord`).

```php
<?php

use Pair\Core\Controller;
use Pair\Html\Breadcrumb;
use Pair\Helpers\Input;
use App\Orm\Person;

class PersonsController extends Controller {

    protected function _init(): void
    {
        $breadcrumb = Breadcrumb::getInstance();
        $breadcrumb->addPath('Persons', 'persons');
    }

    public function addAction()
    {
        $person = new Person();

        $person->populateByRequest();

        if ($person->store()) {

            $this->toastRedirect(
                $this->lang('SUCCESS'),
                $this->lang('PERSON_HAS_BEEN_CREATED'),
                'persons'
            );

        } else {

            // raiseError() throws an exception with the collected message
            $this->raiseError($person);

        }
    }

    public function editAction()
    {
        // ensure the requested id exists and loads a valid record
        $this->getObjectRequestedById(Person::class);

        // show the edit layout
        $this->setView('edit');
    }

    public function changeAction()
    {
        $person = new Person(Input::get('id'));

        $person->populateByRequest();

        if ($person->store()) {

            $this->toastRedirect(
                $this->lang('SUCCESS'),
                $this->lang('PERSON_HAS_BEEN_CHANGED_SUCCESFULLY'),
                'persons'
            );

        } else {

            $this->raiseError($person);

        }
    }

    public function deleteAction()
    {
        $person = $this->getObjectRequestedById(Person::class);

        if ($person->delete()) {

            $this->toastRedirect(
                $this->lang('SUCCESS'),
                $this->lang('PERSON_HAS_BEEN_DELETED_SUCCESFULLY'),
                'persons'
            );

        } else {

            $this->raiseError($person);

        }
    }

}
```

---

## Notes

- Controllers in Pair use `AppTrait` and `LogTrait`, which provide convenient helpers (toast/modal queues, redirects, logging).
- Prefer delegating complex logic to your model; keep actions short and readable.
- Use `setView()` to switch layouts and `loadModelForActions()` to cleanly separate specialized actions.
