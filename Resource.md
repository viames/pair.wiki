# Pair framework: Resource

`Pair\Api\Resource` is the base transformer for API output.

It decouples domain/ActiveRecord objects from JSON response format.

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
'resource' => App\Api\Resources\UserResource::class,
```

Then `CrudController` automatically uses your transformer.

See also: [CrudController](CrudController), [ApiExposable](ApiExposable), [ApiResponse](ApiResponse).
