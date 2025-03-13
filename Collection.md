# Pair framework: Collection class

### Advantages of using a Collection class in PHP

A Collection class provides a structured and convenient way to handle arrays of objects or data, offering enhanced functionality over standard PHP arrays. Here are some key advantages:

#### Improved readability and maintainability

Collections encapsulate common operations like filtering, mapping, and reducing, making the code more expressive and easier to read compared to raw array manipulations.

#### Method chaining for fluent APIs

Many Collection implementations allow method chaining, enabling developers to perform multiple transformations in a single, readable line of code.
```php
$names = $users->filter(fn($user) => $user->isActive())->map(fn($user) => $user->name);
```

#### Type safety and consistency

Unlike PHP arrays, which can contain mixed data types, a Collection can enforce type safety, ensuring that all elements follow a defined structure.

#### Encapsulation of Logic

Business logic related to data manipulation can be encapsulated within the Collection class, keeping controllers and services clean and focused.

#### Performance optimizations

Custom Collection implementations can include optimized operations, such as lazy evaluation or caching, reducing unnecessary computations.

#### Prevention of unexpected modifications
Collections can be designed to be immutable or restrict direct modifications, preventing unintended changes to the dataset.

#### Enhanced debugging and introspection

Collections can implement interfaces like JsonSerializable or ArrayAccess, providing better debugging capabilities and easier conversion to JSON or arrays.

#### Interoperability with framework features

Many modern frameworks (Laravel, Symfony, etc.) leverage Collections to streamline data manipulation, making them a familiar and standardized tool for developers.

## Pair Collection

The `Collection` class in the Pair 2 PHP framework provides a structured approach to managing and manipulating sets of data objects retrieved from a database. It implements several interfaces to enhance its functionality:

- `ArrayAccess`: Allows objects to be accessed as arrays.
- `Iterator`: Enables iteration over the collection with `foreach`.
- `Countable`: Allows the use of `count()` to get the number of items.
- `JsonSerializable`: Facilitates JSON serialization of the collection.

## Class Definition

```php
namespace Pair;

class Collection implements \ArrayAccess, \Iterator, \Countable, \JsonSerializable
{
    // class properties and methods
}
```

## Properties

- `$_data`: An array holding the collection items.
- `$_pointer`: An integer representing the current position in the iterator.

## Constructor

```php
public function __construct(array $data = []) {
    $this->_data = $data;
    $this->_pointer = 0;
}
```

The constructor initializes the collection with an optional array of data and sets the internal pointer to the start.

**Usage Example:**

```php
use Pair\Orm\Collection;

$items = [
    new Item(1, 'First'),
    new Item(2, 'Second'),
    new Item(3, 'Third'),
];

$collection = new Collection($items);
```

## ArrayAccess Methods

### `offsetExists($offset): bool`

Checks if an offset exists in the collection.

**Usage Example:**

```php
if (isset($collection[1])) {
    // offset 1 exists
}
```

### `offsetGet($offset): mixed`

Retrieves the value at a given offset.

**Usage Example:**

```php
$item = $collection[1];
```

### `offsetSet($offset, $value): void`

Sets the value at a specified offset. If no offset is provided, the value is appended to the collection.

**Usage Example:**

```php
$collection[] = new Item(4, 'Fourth'); // appends to the collection
$collection[1] = new Item(1, 'Updated First'); // updates offset 1
```

### `offsetUnset($offset): void`

Unsets the value at a specified offset.

**Usage Example:**

```php
unset($collection[1]);
```

## Iterator Methods

### `current(): mixed`

Returns the current element in the collection.

**Usage Example:**

```php
$currentItem = $collection->current();
```

### `key(): int`

Returns the key of the current element.

**Usage Example:**

```php
$currentKey = $collection->key();
```

### `next(): void`

Moves the pointer to the next element.

**Usage Example:**

```php
$collection->next();
```

### `rewind(): void`

Resets the pointer to the first element.

**Usage Example:**

```php
$collection->rewind();
```

### `valid(): bool`

Checks if the current position is valid.

**Usage Example:**

```php
if ($collection->valid()) {
    // current position is valid
}
```

## Countable Method

### `count(): int`

Returns the number of elements in the collection.

**Usage Example:**

```php
$totalItems = count($collection);
```

## JsonSerializable Method

### `jsonSerialize(): array`

Specifies data to be serialized to JSON.

**Usage Example:**

```php
$jsonData = json_encode($collection);
```

## Additional Methods

### `addItem($item): void`

Adds an item to the collection.

**Usage Example:**

```php
$collection->addItem(new Item(5, 'Fifth'));
```

### `getItem($key): mixed`

Retrieves an item by its key. Returns `null` if the key does not exist.

**Usage Example:**

```php
$item = $collection->getItem(2);
```

### `removeItem($key): void`

Removes an item by its key.

**Usage Example:**

```php
$collection->removeItem(2);
```

### `clear(): void`

Clears all items from the collection.

**Usage Example:**

```php
$collection->clear();
```

### `toArray(): array`

Converts the collection to an array.

**Usage Example:**

```php
$array = $collection->toArray();
```

## Complete Usage Example

```php
use Pair\Orm\Collection;

$items = [
    new Item(1, 'First'),
    new Item(2, 'Second'),
    new Item(3, 'Third'),
];

$collection = new Collection($items);

// add a new item
$collection->addItem(new Item(4, 'Fourth'));

// access an item by offset
print $collection[1]->name; // Outputs: Second

// update an item
$collection[1] = new Item(2, 'Updated Second');

// remove an item
unset($collection[2]);

// iterate over the collection
foreach ($collection as $item) {
    echo $item->name;
}

// convert to array
$array = $collection->toArray();

// get JSON representation
$json = json_encode($collection);
```

In this example, a `Collection` is created with an array of `Item` objects. The collection is then manipulated by adding, updating, and removing items. It is also iterated over, converted to an array, and serialized to JSON.

For more detailed information, refer to the [Pair 2 Framework Documentation](https://viames.github.io/pair/).