# Pair framework: Model

`Pair\Core\Model` is the base class for Pair MVC models.

It provides:

* framework/application access (`$app`)
* DB access (`Database` singleton)
* reusable pagination + ordering helpers
* common item listing/counting for `ActiveRecord`
* internal error list helpers

## Constructor and lifecycle

```php
final public function __construct()
```

Constructor workflow:

1. injects `Application::getInstance()` into `$app`
2. injects `Database::getInstance()` into `$db`
3. executes `_init()` hook inside `try/catch`

`_init()` is optional and meant for model setup:

```php
protected function _init(): void {}
```

Important: exceptions thrown by `_init()` are swallowed in current implementation.

## Magic methods

* `__get(string $name): mixed`
* `__set(string $name, mixed $value): void`
* `__call(string $name, array $arguments): void`

Behavior:

* unknown property access throws `Exception` with `ErrorCodes::PROPERTY_NOT_FOUND`
* unknown method calls throw `Exception` with `ErrorCodes::METHOD_NOT_FOUND`
* `__set()` allows injecting optional runtime dependencies (for example `pagination`)

## Error tracking helpers

* `addError(string $message): void`
* `getLastError(): array|bool`
* `getErrors(): array`

Usage:

```php
$model->addError('Invalid filter');
$all = $model->getErrors();
$last = $model->getLastError();
```

## Pagination and list helpers

### `getActiveRecordObjects(string $class, ?string $orderBy = null, bool $descOrder = false): Collection`

Legacy helper that:

* validates class is an `ActiveRecord` subclass
* sets `$this->pagination->count = $class::countAllObjects()`
* builds SQL with `ORDER BY` and `LIMIT`
* returns `Collection`

Requires a non-null `pagination` object (`Pair\Html\Pagination`) with `start` and `limit`.

### `getOrderOptions(): array`

Default implementation returns `[]`.
Override in child models to expose sortable columns.

### `getOrderLimitSql(array $orderOptions = []): string`

Builds `ORDER BY` + `LIMIT` using:

* router sort value (`Router::getInstance()->order`)
* provided options or `getOrderOptions()`
* `pagination->start` and `pagination->limit`

## Main query methods

### `getItems(string $class, Query|string|null $optionalQuery = null): Collection`

Generic item fetch for ActiveRecord classes.

Behavior:

* invalid class returns empty `Collection`
* query source:
  * `$optionalQuery` if provided
  * otherwise `getQuery($class)`
* if query is `Query`, bindings are extracted and SQL generated
* `ORDER/LIMIT` from `getOrderLimitSql()` are appended only when `$optionalQuery` is `null`

### `countItems(string $class, Query|string|null $optionalQuery = null): int`

Count helper aligned with query type:

* `Query` -> uses optimized `$query->count()`
* `string` -> wraps SQL in `SELECT COUNT(1) FROM (...)`
* fallback -> `0`

### `getQuery(string $class): Query|string`

Default list query:

```php
return Query::table($class::TABLE_NAME);
```

Override this in child models to define module-specific default datasets.

## Example: model with sortable paginated list

```php
<?php

namespace App\Modules\orders;

use Pair\Core\Model;
use Pair\Orm\Query;

class OrdersModel extends Model {

    protected function getOrderOptions(): array
    {
        return [
            1 => '`createdAt` DESC',
            2 => '`total` DESC',
            3 => '`customerName` ASC'
        ];
    }

    protected function getQuery(string $class): Query|string
    {
        return Query::table($class::TABLE_NAME)
            ->where('deleted', '=', 0);
    }

}
```

Controller/service usage:

```php
$model->pagination = $pagination;
$items = $model->getItems(\App\Orm\Order::class);
$total = $model->countItems(\App\Orm\Order::class);
$model->pagination->count = $total;
```

## Example: custom query with bindings

```php
$query = \Pair\Orm\Query::table('orders')
    ->where('status', '=', 'paid');

$rows = $model->getItems(\App\Orm\Order::class, $query);
$total = $model->countItems(\App\Orm\Order::class, $query);
```

## Notes and caveats

* `Model` expects Pair ORM classes (`ActiveRecord`, `Collection`, `Query`) for best integration.
* When using `getItems()` with custom `$optionalQuery`, ordering/limit are not auto-appended.
* `getActiveRecordObjects()` and `getOrderLimitSql()` assume `pagination` is configured.

See also: [Controller](Controller), [ActiveRecord](ActiveRecord), [Query](Query), [Pagination](Pagination), [Database](Database).
