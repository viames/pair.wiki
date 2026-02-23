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

## Additional recipes

### Pagination payload for API endpoints

```php
$result = Query::table('orders')
    ->where('status', 'paid')
    ->paginate(perPage: 25, page: 2);

// ['data' => Collection, 'total' => int, 'per_page' => int, 'current_page' => int, ...]
```

### Aggregate dashboard query

```php
$total = Query::table('orders')->where('status', 'paid')->sum('total');
$count = Query::table('orders')->where('status', 'paid')->count();
```

### Hydrate directly to ActiveRecord objects

```php
$users = Query::table('users')
    ->setModel(\App\Orm\User::class)
    ->where('active', 1)
    ->latest('created_at')
    ->get();
```

## Frequent usage recipes

### 1) Dynamic filters with nested conditions

```php
$q = trim((string)(\Pair\Core\Router::get('q') ?? ''));

$rows = Query::table('users')
    ->where('active', 1)
    ->whereNested(function (\Pair\Orm\Query $query) use ($q) {
        if ($q !== '') {
            $query->where('email', 'like', '%' . $q . '%')
                  ->orWhere('full_name', 'like', '%' . $q . '%');
        }
    })
    ->orderBy('full_name')
    ->get();
```

### 2) `value()` and `pluck()` helpers

```php
$adminEmail = Query::table('users')
    ->where('role', 'admin')
    ->value('email');

$emailsById = Query::table('users')
    ->where('active', 1)
    ->pluck('email', 'id'); // [id => email]
```

### 3) `firstWhere()` for quick lookup

```php
$row = Query::table('users')
    ->firstWhere('email', 'ada@example.com');
```

### 4) `whereExists()` subquery

```php
$customers = Query::table('users u')
    ->whereExists(function (\Pair\Orm\Query $q) {
        $q->from('orders o')
          ->selectRaw('1')
          ->whereColumn('o.user_id', 'u.id')
          ->where('o.status', 'paid');
    })
    ->get();
```

### 5) `joinSub()` for aggregate joins

```php
$totals = Query::table('orders')
    ->select('user_id')
    ->selectRaw('SUM(total) as total_spent')
    ->groupBy('user_id');

$rows = Query::table('users u')
    ->leftJoinSub($totals, 't', 't.user_id', '=', 'u.id')
    ->select('u.id', 'u.email', 't.total_spent')
    ->orderByDesc('t.total_spent')
    ->get();
```

### 6) `unionAll()` for combined feeds

```php
$a = Query::table('orders')->selectRaw(\"id, 'order' as type, created_at\");
$b = Query::table('tickets')->selectRaw(\"id, 'ticket' as type, created_at\");

$feed = $a->unionAll($b)
    ->orderByDesc('created_at')
    ->limit(50)
    ->get();
```

### 7) Row locking in transaction

```php
\Pair\Orm\Database::start();

try {
    $account = Query::table('accounts')
        ->where('id', 1)
        ->lockForUpdate()
        ->first();

    // perform balance update...
    \Pair\Orm\Database::commit();
} catch (\Throwable $e) {
    \Pair\Orm\Database::rollback();
    throw $e;
}
```

## Common pitfalls

* Mixing raw SQL and builder bindings inconsistently.
* Forgetting deterministic `orderBy()` before pagination.
* Using `lockForUpdate()` outside a transaction.

See also: [Database](Database), [ActiveRecord](ActiveRecord), [Collection](Collection), [QueryFilter](QueryFilter).
