# Pair framework: ActiveRecord

`Pair\Orm\ActiveRecord` is Pair's model base class for table-mapped entities.

It combines three responsibilities:

* object/row mapping (`TABLE_NAME`, `TABLE_KEY`, typed binds)
* persistence lifecycle (`create`, `update`, `store`, `delete` + hooks)
* fluent query entry points (`query`, `where`, `latest`, ...)

## Mental model

An `ActiveRecord` object is both data and behavior. It knows how to:

* map class properties to table columns
* cast values consistently when reading/writing
* persist itself and track updates
* expose a model-centric entry point to `Query`

When you need CRUD with domain logic close to the model, this class is the right default.

## Minimal model declaration

```php
<?php

namespace App\Orm;

use Pair\Orm\ActiveRecord;

class Order extends ActiveRecord {

    const TABLE_NAME = 'orders';
    const TABLE_KEY = ['id'];

    protected int $id;
    protected int $customerId;
    protected string $status;
    protected float $total;
    protected bool $paid;
    protected array $tags;
    protected mixed $meta;
    protected ?\DateTime $createdAt;
    protected ?\DateTime $updatedAt;

    protected function _init(): void
    {
        $this->bindAsInteger('id', 'customerId');
        $this->bindAsFloat('total');
        $this->bindAsBoolean('paid');
        $this->bindAsCsv('tags');
        $this->bindAsJson('meta');
        $this->bindAsDatetime('createdAt', 'updatedAt');
    }
}
```

## End-to-end CRUD flow

```php
// CREATE
$order = new Order();
$order->customerId = 12;
$order->status = 'pending';
$order->total = 99.50;
$order->paid = false;
$order->tags = ['new', 'phone'];
$order->meta = (object)['channel' => 'call-center'];
$order->store();

// READ
$loaded = Order::findOrFail($order->getId());

// UPDATE
$loaded->status = 'confirmed';
$loaded->update(['status']);

// QUERY
$list = Order::where('status', '=', 'confirmed')
    ->latest('created_at')
    ->forPage(1, 20)
    ->get();

// DELETE (safe)
if ($loaded->isDeletable()) {
    $loaded->delete();
}
```

## Main methods (deep dive)

### 1) Retrieval by key and attributes: `find`, `findOrFail`, `findByAttributes`, `firstWhere`

Use these methods when your intent is to fetch one model quickly.

```php
$order = Order::find(42); // Order|null

$order = Order::findOrFail(42); // throws PairException if missing

$search = (object)[
    'customerId' => 12,
    'status' => 'pending',
];
$order = Order::findByAttributes($search);

$firstPaid = Order::firstWhere('status', '=', 'paid');
```

Compound key example (`TABLE_KEY = ['tenant_id', 'code']`):

```php
$doc = TenantDocument::find([$tenantId, $code]);
```

### 2) Query entry points: `query`, `where*`, `orderBy`, `latest`, `oldest`

`query()` returns a `Query` already configured with model hydration (`setModel(...)`).

```php
$recentPaid = Order::query()
    ->where('status', '=', 'paid')
    ->whereDate('created_at', '>=', '2026-01-01')
    ->latest('created_at')
    ->limit(50)
    ->get();
```

Shortcut variants keep code compact:

```php
$rows = Order::whereIn('status', ['pending', 'paid'])
    ->whereBetween('created_at', ['2026-02-01', '2026-02-28'])
    ->orderBy('id', 'desc')
    ->get();
```

Important distinction:

* `getAllObjects(['customerId' => 12])` uses model properties.
* `where('customer_id', '=', 12)` uses SQL column names.

### 3) Bulk retrieval helpers: `all`, `getAllObjects`, `countAllObjects`, `exists`

These methods are useful for repository-like reads without writing SQL manually.

```php
$all = Order::all(); // Collection<Order>

$pending = Order::getAllObjects(
    ['status' => 'pending', 'paid' => false],
    ['createdAt' => 'DESC']
);

$pendingCount = Order::countAllObjects(['status' => 'pending']);

$alreadyExists = Order::exists(42);
```

`getAllObjects`/`countAllObjects` validate property names against model binds, so typos fail early.

### 4) Persistence methods: `create`, `update`, `store`, `updateNotNull`

`create()` inserts, `update()` updates, `store()` chooses automatically, `updateNotNull()` behaves like patch.

```php
$order = new Order();
$order->customerId = 12;
$order->status = 'pending';
$order->total = 120.00;
$order->create();

$order->status = 'processing';
$order->update(['status']); // partial update

$order->meta = null;
$order->updateNotNull(); // null properties are skipped
```

`store()` decides update/create based on key population and key existence in DB:

```php
$existing = Order::find(42);
$existing->status = 'paid';
$existing->store(); // update

$new = new Order();
$new->customerId = 88;
$new->status = 'pending';
$new->store(); // create
```

Automatic audit fields: if properties exist, `create`/`update` populate `createdAt`, `updatedAt`, `createdBy`, `updatedBy`.

### 5) Deletion and integrity checks: `delete`, `isDeletable`, `isReferenced`, `existsInDb`

```php
$order = Order::findOrFail(42);

if (!$order->existsInDb()) {
    throw new \RuntimeException('Order already removed');
}

if ($order->isDeletable() && !$order->isReferenced()) {
    $order->delete();
}
```

`isDeletable()` focuses on restrictive FK rules (`RESTRICT`). `isReferenced()` checks whether referencing rows exist.

### 6) Change tracking and refresh: `hasChanged`, `reload`, `getUpdatedProperties`, `hasPropertyUpdated`

`hasChanged()` is public and compares object state with current DB row.

```php
$order = Order::findOrFail(42);
$order->status = 'cancelled';

if ($order->hasChanged()) {
    $order->update();
}

$order->reload(); // discard in-memory changes and re-read from DB
```

`getUpdatedProperties()` and `hasPropertyUpdated()` are protected helpers, useful inside subclass logic:

```php
class Order extends ActiveRecord {
    // ...

    public function changedFields(): array
    {
        return $this->getUpdatedProperties();
    }

    protected function beforeUpdate(): void
    {
        if ($this->hasPropertyUpdated('status') && $this->status === 'paid') {
            // side effect, notification, audit note, ...
        }
    }
}
```

### 7) Request and form integration: `populateByRequest`, `getForm`, `html`, `printHtml`

```php
$order = Order::findOrFail(42);
$order->populateByRequest('status', 'total', 'paid');
$order->updateNotNull();
```

```php
$form = $order->getForm();
// Automatic controls based on db column metadata + binded property types.
echo $form->render();
```

```php
echo $order->html('status');
echo $order->html('createdAt');
$order->printHtml('total');
```

### 8) Relations and navigation: `getParent`, `getParentProperty`, `getRelateds`, dynamic `__call`, `getLast`, `getPrevious`

```php
$customer = $order->getParent('customerId', \App\Orm\Customer::class);
$customerName = $order->getParentProperty('customerId', 'fullName');

$customer = \App\Orm\Customer::findOrFail(12);
$orders = $customer->getRelateds(\App\Orm\Order::class);
```

Dynamic relation helpers via `__call` (if class/FK resolution is available):

```php
$customer = $order->getCustomer();
$orders = $customer->getOrders();
```

Sequential navigation helpers:

```php
$last = Order::getLast();
$previous = $order->getPrevious();
```

### 9) Serialization and API output: `toArray`, `toJson`, `convertToStdClass`, `jsonSerialize`

```php
$array = $order->toArray();
$json = $order->toJson(JSON_PRETTY_PRINT);
$public = $order->convertToStdClass(['id', 'status', 'total']);
```

`jsonSerialize()` makes model instances serializable in JSON responses.

### 10) Date formatting helpers: `formatDate`, `formatDateTime`

```php
echo $order->formatDate('createdAt');          // localized date
echo $order->formatDateTime('updatedAt');      // localized datetime
echo $order->formatDateTime('updatedAt', 'Y-m-d H:i:s');
```

### 11) Type bindings and lifecycle hooks

Bindings in `_init()` define cast behavior when reading from DB and writing back:

* `bindAsBoolean`
* `bindAsInteger`
* `bindAsFloat`
* `bindAsDatetime`
* `bindAsCsv`
* `bindAsJson`

Hooks are the extension points for domain rules:

* `beforeCreate` / `afterCreate`
* `beforeUpdate` / `afterUpdate`
* `beforeStore` / `afterStore`
* `beforeDelete` / `afterDelete`
* `beforePopulate` / `afterPopulate`
* `beforePrepareData` / `afterPrepareData`

Example:

```php
class Order extends ActiveRecord {

    protected function beforeCreate(): void
    {
        if (!$this->status) {
            $this->status = 'pending';
        }
    }

    protected function beforeUpdate(): void
    {
        if ($this->hasPropertyUpdated('status') && $this->status === 'paid' && !$this->paid) {
            $this->paid = true;
        }
    }

    protected function beforeDelete(): void
    {
        if (!$this->isDeletable()) {
            throw new \RuntimeException('Order cannot be deleted due to foreign key constraints');
        }
    }
}
```

## Practical cookbook (additional examples)

### Upsert from external payload

```php
$ext = (object)[
    'customerId' => 12,
    'status' => 'pending',
    'total' => 150.00,
];

$order = Order::findByAttributes((object)['customerId' => $ext->customerId, 'status' => 'pending'])
    ?? new Order();

$order->customerId = $ext->customerId;
$order->status = $ext->status;
$order->total = $ext->total;
$order->store();
```

### PATCH endpoint that ignores nulls

```php
$order = Order::findOrFail((int)$id);
$order->populateByRequest('status', 'total', 'paid', 'meta');
$order->updateNotNull();

return $order->toArray();
```

### List endpoint with ActiveRecord hydration + pagination

```php
$page = max(1, (int)($_GET['page'] ?? 1));

$result = Order::query()
    ->where('customer_id', '=', 12)
    ->latest('created_at')
    ->paginate(perPage: 25, page: $page);

// $result['items'] is Collection<Order>
```

### Lightweight lookup cache for small tables

```php
$country = \App\Orm\Country::getObjectByCachedList('iso2', 'IT');

// invalidate list cache after data updates
\App\Orm\Country::unsetCachedList();
```

### Clone an existing record as template

```php
$template = Order::findOrFail(42);
$copy = clone $template; // key reset, object is no longer loaded-from-db
$copy->status = 'draft';
$copy->store(); // inserts new row
```

## Secondary methods (short reference)

The following section intentionally keeps secondary/internal methods concise.

### Public Static Methods

* `public static all()` - Return a Collection with all ActiveRecord(s) found in the database.
* `final public static countAllObjects($filters = [])` - Count all objects of the inherited class with where conditions and order clause.
* `final public static exists(mixed $keys)` - Return true if db record with passed primary or compound key exists. Faster method.
* `public static find(int|string|array $primaryKey)` - Search an object in the database with the primary key equivalent to the value passed in the parameter
* `public static findByAttributes(\stdClass $attributes)` - Search and return an object in the database with fields and values passed in the parameter.
* `public static findOrFail(int|string|array $primaryKey)` - Search an object in the database with the primary key equivalent to the value passed in the parameter
* `public static firstWhere(string|callable|array $column, mixed $operator = null, mixed $value = null)` - Begin a fluent query with a where clause and return the first result.
* `final public static getAllObjects(?array $filters = [], string|array $orderBy = [])` - Gets all objects of the inherited class with where conditions and order clause.
* `public static getEncryptedColumnsQuery(?string $tableAlias = null)` - Return the SELECT query code for columns mapped to encrypted properties. Empty string in case of no encrypted properties.
* `public static getLast()` - Return last insert record object for single, auto-increment primary key.
* `final public static getObjectByCachedList(string $property, $value)` - Get the name of db field mapped by a class property. Null if not found.
* `final public static getObjectByQuery(string $query, array $params = [])` - Get one object of inherited class as result of the query run.
* `final public static getObjectsByQuery(string $query, array $params = [])` - Get all objects of inherited class as result of the query run.
* `public static getQueryColumns()` - Return the query column list, in case there are encryptable columns or just *.
* `public static hasSimpleKey()` - Reveal if children class has a simple key as integer or string.
* `final public static hydrateFromRow(\stdClass $row)` - Create a new ActiveRecord instance from a database row and mark it as loaded.
* `final public static isEmptiable(string $columnName)` - Check whether the DB-table-column is capable to store empty strings.
* `final public static isNullable(string $columnName)` - Check whether the DB-table-column is capable to store null values.
* `public static latest(string $column = 'created_at')` - Begin a fluent query ordered by latest (created_at desc).
* `public static oldest(string $column = 'created_at')` - Begin a fluent query ordered by oldest (created_at asc).
* `public static orderBy(string $column, string $direction = 'asc')` - Begin a fluent query with an order by clause.
* `public static query()` - Get a new query builder instance for this model.
* `final public static unsetCachedList()` - Load all records in a table from the DB and store them in the Application cache,
* `public static where(string|callable|array $column, mixed $operator = null, mixed $value = null)` - Begin a fluent query with a where clause.
* `public static whereBetween(string $column, array $values)` - Begin a fluent query with a where between clause.
* `public static whereDate(string $column, mixed $operator = null, mixed $value = null)` - Begin a fluent query with a where date clause.
* `public static whereDay(string $column, mixed $operator = null, mixed $value = null)` - Begin a fluent query with a where day clause.
* `public static whereIn(string $column, array|Query|callable|string $values)` - Begin a fluent query with a where in clause.
* `public static whereMonth(string $column, mixed $operator = null, mixed $value = null)` - Begin a fluent query with a where month clause.
* `public static whereNotIn(string $column, array|Query|callable|string $values)` - Begin a fluent query with a where not in clause.
* `public static whereNotNull(string $column)` - Begin a fluent query with a where not null clause.
* `public static whereNull(string $column)` - Begin a fluent query with a where null clause.
* `public static whereTime(string $column, mixed $operator = null, mixed $value = null)` - Begin a fluent query with a where time clause.
* `public static whereYear(string $column, mixed $operator = null, mixed $value = null)` - Begin a fluent query with a where year clause.

### Public Instance Methods

* `public __call(string $name, array $arguments)` - Handles calls to dummy methods that return objects linked by foreign keys of the db between
* `public __clone()` - Clone the object, resetting its primary key(s) and updated properties.
* `final public __construct($initParam = null)` - Base class for active record pattern. Supports tables with a primary key, not suitable for compound key.
* `public __debugInfo()` - Called by var_dump() when dumping an object to get the relevant object properties.
* `public __get(string $name)` - Return property’s value if set. Throw an exception and return null if not set.
* `public __isset(string $name)` - Magic method required by array_columns().
* `public __set(string $name, mixed $value)` - Magic method to set an object property value. If DateTime property, will properly manage integer or string date.
* `public addError(string $message)` - Add an error to object’s error list.
* `public areKeysPopulated()` - Return true if each key property has a value.
* `public convertToStdClass(?array $wantedProperties = null)` - Convert this object with hidden properties, to a stdClass. Useful, for example, to print the object as JSON.
* `final public create()` - Create this object as new database record and will assign its primary key
* `final public delete()` - Deletes this object’s line from database and returns deletion success.
* `final public existsInDb()` - Check if this object still exists in DB as record. Return true if exists.
* `final public formatDate(string $prop, ?string $format = null)` - Securely formats and returns the value of a DateTime field with the date only if valid, otherwise null.
* `final public formatDateTime(string $prop, ?string $format = null)` - Securely formats and returns the value of a DateTime field with the time if valid, otherwise null.
* `final public getAllProperties()` - Utility that works like \get_object_vars() but restricted to bound properties.
* `final public getCache($name)` - Returns a variable, null in case of variable not found.
* `final public getErrors()` - Return an array with text of all errors.
* `public getForm()` - Generate a Form object with proper controls type already populated with object properties.
* `final public getId()` - Returns unique ID of inherited object or in case of compound key, an indexed array.
* `final public getLastError()` - Return text of latest error. In case of no errors, return false.
* `final public getParent(string $parentProperty, ?string $className = null)` - Return the Pair\Orm\ActiveRecord inherited object parented to this by a ForeignKey in DB-table. Cached method.
* `final public getParentProperty(string $parentProperty, string $wantedProperty)` - Extended method to return a property value of the Pair\Orm\ActiveRecord inherited object parent to
* `public getPrevious()` - Return previous record object, for single, auto-increment primary key.
* `final public getPropertyType(string $name)` - Return the property PHP type (bool, DateTime, float, int, string, csv and json).
* `final public getRelateds(?string $refClass = null)` - Return a list of ActiveRecord objects related to this object. Can be filtered by a
* `final public hasChanged()` - Compare object properties with related DB table columns, with proper cast. Doesn’t
* `public html(string $name, array $params = [])` - Return an object property or method properly formatted and escaped as HTML string.
* `public isCryptAvailable()` - Check wheter options crypt key has been defined into .env file.
* `public isDeletable()` - Check whether record of this object is deletable based on inverse foreign-key list.
* `final public isLoaded()` - Returns true if inherited object has been loaded from db.
* `public isReferenced()` - Check if this object has foreign keys that constraint it. Return true in case of
* `final public issetCache(string $name)` - Returns true if object’s cache variable has been previously set.
* `public jsonSerialize()` - Function for serializing the object through json response.
* `public populateByRequest()` - Populates the inherited object with input vars with same name as properties.
* `public printHtml(string $name)` - Output an object property or method properly formatted and escaped.
* `final public reload()` - Update this object from the current DB record with same primary key.
* `final public resetErrors()` - Reset the object error list.
* `final public setCache(string $name, $value)` - Adds to object’s cache a variable.
* `final public store()` - Create into database the current object values or update it if exists based on table’s
* `final public unsetCache(string $name)` - Reset a cache variable by its name.
* `final public update(mixed $properties = null)` - Store into db the current object properties with option to write only a subset of
* `final public updateNotNull()` - Store into db the current object properties avoiding null properties.

### Protected Methods

* `protected _init()` - Method called by constructor just before populate this object.
* `protected afterCreate()` - Hook called after create() method execution.
* `protected afterDelete()` - Hook called after the mapped DB record’s deletion.
* `protected afterPopulate()` - Hook called after populate() method execution.
* `protected afterPrepareData(\stdClass &$dbObj)` - Hook called after prepareData() method execution.
* `protected afterStore()` - Hook called after store() method execution.
* `protected afterUpdate()` - Hook called after update() or updateNotNull() method execution.
* `protected beforeCreate()` - Hook called before create() method execution.
* `protected beforeDelete()` - Hook called before delete() method execution.
* `protected beforePopulate(\stdClass &$dbRow)` - Hook called before populate() method execution.
* `protected beforePrepareData()` - Hook called before prepareData() method execution.
* `protected beforeStore()` - Hook called before store() method execution.
* `protected beforeUpdate()` - Hook called before update() or updateNotNull() method execution.
* `final protected bindAsBoolean()` - Set boolean variable names for convertion when populating the object and
* `final protected bindAsCsv()` - Set CSV type variable names for convertion when populating the object and
* `final protected bindAsDatetime()` - Set DateTime variable names for convertion when populating the object and
* `final protected bindAsFloat()` - Set float variable names for convertion when populating the object and
* `final protected bindAsInteger()` - Set integer variable names for convertion when populating the object and
* `final protected bindAsJson()` - Set JSON type variable names for convertion when populating the object and
* `protected static getBinds()` - Returns array with matching object property name on mapped db columns.
* `final protected getUpdatedProperties()` - Returns the list of properties whose value has changed since the record was last
* `final protected hasPropertyUpdated(string $name)` - Checks whether the property with the name passed as a parameter has changed with

### Private Methods

* `private castBindedProperty(string $name, mixed $value)` - Return the casted value of a property, based on its Pair’s property-type.
* `private checkRecordExists(string $table, string $column, $value)` - Check if a record with column=value exists.
* `private convertToDatetime(mixed $value)` - This method will convert a value to a Datetime property starting from a string or DateTime obj.
* `private static getColumnType(string $fieldName)` - Create an object for a table column configuration within an object or null if column
* `private static getEncryptableFields()` - Return list of encryptable db-column names, if any.
* `private getKeysForEventlog()` - Return a list of primary or compound key of this object.
* `private getSqlKeyConditions()` - Build a list of SQL conditions to select the current mapped object into DB.
* `private getSqlKeyValues()` - Return an indexed array with current table key values regardless of object
* `private static hasCompoundKey()` - Reveal if children class has a compound key as array made by one field at least.
* `private isInSharedCache(string $property)` - Check if a property of this inherited object is stored in common cache.
* `private isKeyProperty(string $propertyName)` - Check if a property is mapped to a table primary or compound key field for this object.
* `private loadFromDb(int|string|array $key)` - Load object from DB and bind with its properties. If DB record is not found,
* `private populate(\stdClass $dbRow)` - Bind the object properties with all columns coming from database translating the
* `private prepareData(array $properties)` - Creates an object with all instance properties for an easy next SQL query for

### Additional methods (no inline docblock summary in source)

* `public unserialize(mixed $data)` - Restore model state from serialized payload.
* `private getKeysValues()` - Internal helper used to read key-property values for SQL key conditions and logs.

## Practical notes

* `store()` chooses update/create using key population + existence checks.
* `create()`/`update()` auto-manage `createdAt`/`updatedAt` and `createdBy`/`updatedBy` when properties exist.
* Cache helpers (`getCache`, `setCache`, `unsetCache`, `issetCache`, `getObjectByCachedList`, `unsetCachedList`) are useful for small lookup tables and repeated reads.
* Fluent query shortcuts exposed by ActiveRecord return `Query` and are table-column oriented.

See also: [Query](Query), [Collection](Collection), [Model](Model), [Database](Database), [Form](Form), [FormControl](FormControl).
