# Pair framework: Migration

`Pair\Models\Migration` tracks executed migrations.

## Main methods

* `executionTime(): string`

Lifecycle/config:

* `_init()` defines migration record schema

## Implementation example

```php
$migration = \Pair\Models\Migration::findByName('202602230900_create_orders');

if ($migration) {
    echo $migration->executionTime();
}
```

## Notes

* Useful for migration dashboards and execution diagnostics.

See also: [Database](Database), [Query](Query).
