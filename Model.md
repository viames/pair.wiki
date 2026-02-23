# Pair framework: Model class

The `Model` class is the **base class** for application models in Pair.

It provides a small set of utilities that almost every backoffice module needs:

- a ready-to-use `Application` instance (`$this->app`);
- a database handler (`Database::getInstance()`);
- an internal error list (`addError()`, `getErrors()`, `getLastError()`);
- helpers to build **paginated lists** of `ActiveRecord` objects (`getItems()`, `countItems()`);
- a standard hook (`_init()`) executed at construction time.

> In Pair, business logic should live in models. Controllers should orchestrate the flow and keep themselves thin.

---

## How it is usually used

A typical flow for a list page is:

1. Create a model instance.
2. Attach a `Pagination` object (usually created by the View).
3. Retrieve items through `getItems()` and compute total count with `countItems()`.
4. Render the results.

Example (controller-like pseudocode):

```php
<?php

use Pair\Html\Pagination;
use App\Models\PersonsModel;
use App\Orm\Person;

$model = new PersonsModel();

// pagination is typically prepared by the view,
// but you can attach it from the controller as well:
$model->pagination = new Pagination();
$model->pagination->limit = 25;
$model->pagination->start = 0;

// fetch items (with automatic ORDER/LIMIT if configured)
$persons = $model->getItems(Person::class);

// total count for pagination UI
$model->pagination->count = $model->countItems(Person::class);
```

---

## Class constructor

### `__construct()`

The constructor is `final` and performs these operations:

1. Retrieve singleton objects:
   - `$this->app = Application::getInstance()`
   - `$this->db  = Database::getInstance()`
2. Executes the `_init()` hook (if overridden by the child model).

```php
final public function __construct()
```

`_init()` is wrapped in a `try/catch` so your model can optionally throw exceptions during initialization without breaking the application startup.

---

## Magic methods

### `__get(string $name): mixed`

Returns the value of an existing property or `null` if it exists but is not set.

If the property does not exist, it throws an exception with error code `ErrorCodes::PROPERTY_NOT_FOUND`.

Typical use: read injected properties like `pagination` in a safe way.

```php
$pagination = $model->pagination; // returns Pagination or null
```

### `__set(string $name, mixed $value): void`

Sets a property on the model.

This is especially useful to inject optional dependencies, such as `pagination`, without exposing public setters for each one.

```php
$model->pagination = new Pagination();
```

### `__call(string $name, array $arguments): void`

Called when a non-existent method is invoked on the model.

It always throws an exception with error code `ErrorCodes::METHOD_NOT_FOUND`. This is useful to detect typos early.

---

## Lifecycle hook

### `_init(): void`

A protected hook executed by the constructor.

Default implementation does nothing:

```php
protected function _init(): void {}
```

Override it in child models to perform initialization (e.g., define defaults, pre-load shared data, validate required configuration).

Example:

```php
<?php

namespace App\Models;

use Pair\Core\Model;

class PersonsModel extends Model {

    protected function _init(): void
    {
        // example: define a default pagination if not injected
        if (!$this->pagination) {
            $this->pagination = new \Pair\Html\Pagination();
            $this->pagination->limit = 25;
            $this->pagination->start = 0;
        }
    }

}
```

---

## Error handling helpers

### `addError(string $message): void`

Adds an error message to the internal error list.

```php
$model->addError('Invalid email address');
```

### `getLastError(): array|bool`

Returns the last error that was added, or `false` if there are no errors.

```php
$err = $model->getLastError();
if ($err !== false) {
    // show it to the user
}
```

> Note: the internal implementation stores whatever is pushed into the list; in common usage it’s a string message.

### `getErrors(): array`

Returns the full list of tracked errors.

```php
foreach ($model->getErrors() as $message) {
    // render message
}
```

---

## Pagination and lists (ActiveRecord)

Many backoffice pages need the same “list with pagination and sorting” pattern.
`Model` standardizes it by working with `Pair\Orm\ActiveRecord` classes.

### `getItems(string $class, Query|string|null $optionalQuery = null): Collection`

Returns a `Collection` of objects for the given ActiveRecord class, applying pagination and ordering.

- `$class` must be the fully qualified class name of an `ActiveRecord`.
- `$optionalQuery` can override the default query. When omitted, the model uses:
  - `getQuery($class)` + `getOrderLimitSql()`

If `$class` is not a valid ActiveRecord subclass, it returns an empty `Collection`.

Example:

```php
use App\Orm\Person;

$persons = $model->getItems(Person::class);
```

Example with a custom query:

```php
use App\Orm\Person;

$sql = 'SELECT * FROM `' . Person::TABLE_NAME . '` WHERE `active` = 1';
$persons = $model->getItems(Person::class, $sql);
```

> Tip: if you provide a custom query, you are responsible for adding WHERE/JOIN logic. Ordering/LIMIT can still be handled by `getOrderLimitSql()` if you append it.

---

### `countItems(string $class, Query|string|null $optionalQuery = null): int`

Returns the total number of available objects.

- If `$optionalQuery` is a `Query` object, it uses `$optionalQuery->toSql()`.
- If it is a string, it uses the string as-is.
- Otherwise it falls back to `getQuery($class)`.

Counting is performed as:

```sql
SELECT COUNT(1) FROM ( <your query> ) AS `result`
```

Example:

```php
use App\Orm\Person;

$total = $model->countItems(Person::class);
$model->pagination->count = $total;
```

Example counting the same filtered list:

```php
use App\Orm\Person;

$sql = 'SELECT * FROM `' . Person::TABLE_NAME . '` WHERE `active` = 1';
$total = $model->countItems(Person::class, $sql);
```

---

### `getQuery(string $class): Query|string`

Builds the base query used by `getItems()` and `countItems()` when no `$optionalQuery` is provided.

Default implementation:

```php
return 'SELECT * FROM `' . $class::TABLE_NAME . '`';
```

Override this in child models to define the default list for the module.

Example:

```php
<?php

namespace App\Models;

use Pair\Core\Model;
use Pair\Orm\Query;

class PersonsModel extends Model {

    protected function getQuery(string $class): Query|string
    {
        // simplest form: plain SQL string
        return 'SELECT * FROM `' . $class::TABLE_NAME . '` WHERE `deleted` = 0';
    }

}
```

---

## Ordering helpers

### `getOrderOptions(): array`

Returns an array of ordering options that can be selected via routing (typically using `Router` parameters).

Default implementation returns an empty array.  
Override it in child models to enable sorting.

Example:

```php
protected function getOrderOptions(): array
{
    return [
        1 => '`created_at` DESC',
        2 => '`last_name` ASC, `first_name` ASC',
        3 => '`email` ASC',
    ];
}
```

---

### `getOrderLimitSql(array $orderOptions = []): string`

Returns the SQL fragment for ordering and limiting results based on:

- current pagination (`$this->pagination->start`, `$this->pagination->limit`);
- ordering options provided as argument or returned by `getOrderOptions()`;
- router parameter `$router->order` (when present), otherwise the first option is used.

What it produces:

- optionally: ` ORDER BY <selected option>`
- always: ` LIMIT <start>, <limit>`

Example (default list query with sorting and pagination):

```php
use App\Orm\Person;

$query = $model->getQuery(Person::class) . $model->getOrderLimitSql();
$items = Person::getObjectsByQuery($query);
```

> Note: ordering selection uses `Router::getInstance()->order`. The exact URL format depends on your routing rules, but the intent is to let the UI choose sorting (e.g. clicking “Sort by name”).

---

## Legacy helper

### `getActiveRecordObjects(string $class, ?string $orderBy = null, bool $descOrder = false): Collection`

Returns a paginated list of objects for a given ActiveRecord class and also sets:

```php
$this->pagination->count = $class::countAllObjects();
```

It builds a query:

- `SELECT * FROM <TABLE>`
- optional `ORDER BY <field> ASC|DESC`
- `LIMIT <start>, <limit>`

This method is useful for simple lists where you want to pass a raw column name as `$orderBy`.

Example:

```php
use App\Orm\Person;

$persons = $model->getActiveRecordObjects(Person::class, 'last_name', false);
```

---

## Practical example: a complete module list model

```php
<?php

namespace App\Models;

use Pair\Core\Model;
use Pair\Orm\Query;

class PersonsModel extends Model {

    protected function getOrderOptions(): array
    {
        return [
            1 => '`created_at` DESC',
            2 => '`last_name` ASC, `first_name` ASC',
            3 => '`email` ASC',
        ];
    }

    protected function getQuery(string $class): Query|string
    {
        return 'SELECT * FROM `' . $class::TABLE_NAME . '` WHERE `deleted` = 0';
    }

}
```

Then in your controller / view you can:

```php
use App\Models\PersonsModel;
use App\Orm\Person;

$model = new PersonsModel();
$model->pagination = new \Pair\Html\Pagination();
$model->pagination->limit = 25;
$model->pagination->start = 0;

$items = $model->getItems(Person::class);
$model->pagination->count = $model->countItems(Person::class);
```

---

## Notes

- `Model` is not an `ActiveRecord`. It **coordinates queries and lists**, while records represent rows.
- Always ensure `pagination` is available before calling list methods (`getItems()`, `getOrderLimitSql()`, `getActiveRecordObjects()`).
- For more complex lists, override `getQuery()` and use `$optionalQuery` when needed.

## Quick reference of extension points

* `_init(): void` for model setup.
* `getOrderOptions(): array` to map router order IDs to SQL fragments.
* `getQuery(string $class): Query|string` as the base list query.
* `getItems(...)` and `countItems(...)` as the standard paginated pair.
* `addError()`, `getErrors()`, `getLastError()` for model-level validation/business errors.

## Practical pattern: custom filtered query

```php
protected function getQuery(string $class): \Pair\Orm\Query|string
{
    $q = \Pair\Core\Router::get('q');
    $query = \Pair\Orm\Query::table($class::TABLE_NAME);

    if ($q) {
        $query->where('full_name', 'like', '%' . $q . '%');
    }

    return $query;
}
```
