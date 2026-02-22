# Pair framework: Query

`Pair\Orm\Query` is Pair’s fluent SQL SELECT query builder.

It supports joins, nested conditions, pagination, aggregates, unions, row locks, and optional hydration into ActiveRecord models.

## Create a query

```php
use Pair\Orm\Query;

$query = Query::table('users');
```

Equivalent:

```php
$query = (new Query())->from('users');
```

## Core builder methods

### Select / from

* `select(...)`
* `addSelect(...)`
* `selectRaw(string $sql, array $bindings = [])`
* `from(string $table)`
* `fromRaw(string $sql, array $bindings = [])`
* `fromSub(Query|callable|string $query, string $as)`

### Where clauses

* `where(...)`, `orWhere(...)`
* `whereRaw(...)`, `orWhereRaw(...)`
* `whereIn(...)`, `whereNotIn(...)`
* `whereNull(...)`, `whereNotNull(...)`
* `whereBetween(...)`, `whereNotBetween(...)`
* `whereExists(...)`, `whereNotExists(...)`
* `whereDate(...)`, `whereDay(...)`, `whereMonth(...)`, `whereYear(...)`, `whereTime(...)`
* `whereNested(callable $callback)`
* `whereColumn(...)`

### Joins

* `join(...)`, `leftJoin(...)`, `rightJoin(...)`, `crossJoin(...)`
* `joinWhere(...)`, `leftJoinWhere(...)`, `rightJoinWhere(...)`
* `joinRaw(...)`
* `joinSub(...)`, `leftJoinSub(...)`, `rightJoinSub(...)`

### Grouping / ordering / pagination

* `groupBy(...)`, `groupByRaw(...)`
* `having(...)`, `orHaving(...)`, `havingRaw(...)`, `havingNested(...)`
* `orderBy(...)`, `orderByDesc(...)`, `orderByRaw(...)`
* `latest(...)`, `oldest(...)`
* `limit(...)`, `offset(...)`, `take(...)`, `skip(...)`
* `forPage(int $page, int $perPage)`
* `paginate(int $perPage = 15, int $page = 1, string|array $columns = ['*']): array`

### Aggregates and helpers

* `count(...)`, `sum(...)`, `avg(...)`, `min(...)`, `max(...)`
* `exists()`, `doesntExist()`
* `value(string $column)`
* `pluck(string $column, ?string $key = null)`

### Fetching results

* `get(): Collection`
* `first(): stdClass|ActiveRecord|null`
* `firstOrFail()`
* `firstWhere(...)`

### SQL / bindings

* `toSql(): string`
* `getBindings(): array`
* `__toString()` (returns SQL)

## ActiveRecord hydration

Use `setModel()` to hydrate query results as model objects:

```php
$users = Query::table('users')
    ->setModel(App\Models\User::class)
    ->where('active', 1)
    ->get();
```

Without model, result rows are `stdClass`.

## Locks

* `lock(true)` / `lock('FOR UPDATE')`
* `lockForUpdate()`
* `sharedLock()`

## End-to-end example

```php
$rows = Query::table('orders o')
    ->select('o.id', 'o.total', 'u.email')
    ->join('users u', 'u.id', '=', 'o.user_id')
    ->where('o.status', 'paid')
    ->whereBetween('o.created_at', ['2026-01-01', '2026-01-31'])
    ->orderByDesc('o.created_at')
    ->forPage(1, 50)
    ->get();
```

See also: [Database](Database), [ActiveRecord](ActiveRecord), [Collection](Collection), [QueryFilter](QueryFilter).
