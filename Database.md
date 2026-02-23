# Pair framework: Database

`Pair\Orm\Database` manages PDO access and low-level SQL execution.

It is a singleton used by ORM and API layers.

## Singleton and connection

### `Database::getInstance(): Database`

Returns singleton DB object.

### `connect(): void` / `connectPersistent(): void`

Open normal or persistent PDO connection.

### `isConnected(): bool`
### `disconnect(): void`

Check/close active connection.

## Execute SQL

### `Database::run(string $query, array $params = []): int`

Executes query and returns affected rows.

```php
Database::run('UPDATE users SET active = ? WHERE id = ?', [1, 42]);
```

### `Database::load(string $query, array $params = [], int $option = Database::OBJECT_LIST)`

Executes query and returns typed result by option.

Common options:

* `Database::OBJECT_LIST`
* `Database::OBJECT`
* `Database::RESULT_LIST`
* `Database::RESULT`
* `Database::COUNT`
* `Database::DICTIONARY`
* `Database::COLLECTION`

Example:

```php
$user = Database::load(
    'SELECT * FROM users WHERE id = ?',
    [42],
    Database::OBJECT
);
```

## Transactions

### `Database::start(): void`
### `Database::commit(): void`
### `Database::rollback(): void`

```php
Database::start();

try {
    Database::run('UPDATE accounts SET balance = balance - ? WHERE id = ?', [100, 1]);
    Database::run('UPDATE accounts SET balance = balance + ? WHERE id = ?', [100, 2]);
    Database::commit();
} catch (\Throwable $e) {
    Database::rollback();
    throw $e;
}
```

## Schema/introspection helpers

* `tableExists(string $tableName): bool`
* `describeTable(string $tableName): array`
* `describeColumn(string $tableName, string $column): ?stdClass`
* `getForeignKeys(string $tableName): array`
* `getInverseForeignKeys(string $tableName): array`
* `isAutoIncrement(string $tableName): bool`
* `isVirtualGenerated(string $tableName, string $columnName): bool`

## Object-level insert/update helpers

### `insertObject(string $table, stdClass $object, ?array $encryptables = []): bool`
### `updateObject(string $table, stdClass &$object, stdClass $key, ?array $encryptables = []): int`

These helpers support:

* null handling
* bool and DateTime conversion
* optional AES encryption for selected columns (`AES_CRYPT_KEY`)

## Charset and utilities

* `setUtf8unicode(): void`
* `quote(string $text): string`
* `escape(string $text): string`
* `getLastInsertId(): string|bool`
* `getMysqlVersion(): string|false`

## Notes

* DB errors throw `PairException` or `CriticalException`.
* Query execution is logged via LogBar integration.
* `setUtf8unicode()` is automatically used when `DB_UTF8=true` in app boot.

See also: [Query](Query), [ActiveRecord](ActiveRecord), [Configuration-file](Configuration-file).

## Additional implementation examples

### Prepared SELECT with named parameters

```php
$users = Database::load(
    'SELECT id, email FROM users WHERE created_at >= :from AND active = :active',
    [':from' => '2026-01-01 00:00:00', ':active' => 1],
    Database::OBJECT_LIST
);
```

### Insert using `insertObject()`

```php
$row = new stdClass();
$row->email = 'hello@example.com';
$row->active = 1;
$row->createdAt = new DateTimeImmutable('now');

Database::getInstance()->insertObject('users', $row);
```

### Update using `updateObject()`

```php
$row = new stdClass();
$row->email = 'updated@example.com';

$key = new stdClass();
$key->id = 42;

Database::getInstance()->updateObject('users', $row, $key);
```
