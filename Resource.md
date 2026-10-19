# Pair framework: Resource

`Pair\Api\Resource` is the base transformer for API output.

It decouples domain/ActiveRecord objects from JSON response format.
In Pair v4, it remains a compatibility bridge. Prefer [`ReadModel`](ReadModel) and the `readModel` configuration key for new API contracts.

## Core methods

### `__construct(mixed $data)`

Stores the underlying object/data instance.

### `toArray(): array` (abstract)

Must be implemented in each resource class.

### `jsonSerialize(): array`

Returns `toArray()` so resources are directly serializable with `json_encode()`.

### `Resource::collection(iterable $items): array`

Transforms many items into an array of resource arrays.

## Implementation example

```php
<?php

namespace App\Api\Resources;

use Pair\Api\Resource;

class UserResource extends Resource {

    public function toArray(): array
    {
        $u = $this->data;

        return [
            'id' => (int)$u->id,
            'name' => (string)$u->name,
            'email' => (string)$u->email,
            'active' => (bool)$u->active,
        ];
    }

}
```

## Usage examples

Single item:

```php
$data = (new UserResource($user))->toArray();
ApiResponse::respond($data);
```

Collection:

```php
$data = UserResource::collection($users);
ApiResponse::respond($data);
```

## With CrudController

In model API config:

```php
$config = [
	'resource' => App\Api\Resources\UserResource::class,
];
```

Then `CrudController` automatically uses your transformer.

## Frequent usage recipes

### Include nested relation data

```php
class UserResource extends \Pair\Api\Resource {

    public function toArray(): array
    {
        $u = $this->data;

        return [
            'id' => (int)$u->id,
            'email' => (string)$u->email,
            'group' => $u->groupId ? [
                'id' => (int)$u->groupId
            ] : null,
        ];
    }
}
```

### Stable API formatting (dates, booleans, nullable fields)

```php
class OrderResource extends \Pair\Api\Resource {

    public function toArray(): array
    {
        $o = $this->data;

        return [
            'id' => (int)$o->id,
            'total' => (float)$o->total,
            'paid' => (bool)$o->paid,
            'createdAt' => $o->formatDateTime('createdAt', 'Y-m-d H:i:s'),
            'note' => $o->note ? (string)$o->note : null,
        ];
    }
}
```

### Use collection transformation in custom actions

```php
$orders = \App\Orm\Order::latest()->limit(50)->get();
$data = \App\Api\Resources\OrderResource::collection($orders);

\Pair\Api\ApiResponse::respond($data);
```

## Common pitfalls

* Leaking internal model fields by returning raw `toArray()` everywhere.
* Inconsistent types across endpoints (string vs int/bool).
* Heavy N+1 relation calls inside `toArray()` without caching strategy.

See also: [CrudController](CrudController), [ApiExposable](ApiExposable), [ApiResponse](ApiResponse).
