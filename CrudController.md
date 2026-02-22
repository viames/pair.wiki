# Pair framework: CrudController

`Pair\Api\CrudController` extends `ApiController` and auto-exposes CRUD endpoints for ActiveRecord models.

## Register resources

Use `crud()` in `_init()`:

```php
<?php

namespace App\Modules\Api;

use Pair\Api\CrudController as BaseCrudController;
use App\Models\Faq;

class ApiController extends BaseCrudController {

    protected function _init(): void
    {
        parent::_init();
        $this->crud('faqs', Faq::class);
    }

}
```

Generated endpoints for `faqs`:

* `GET /api/faqs`
* `GET /api/faqs/{id}`
* `POST /api/faqs`
* `PUT /api/faqs/{id}` (`PATCH` too)
* `DELETE /api/faqs/{id}`

## Important public methods

### `crud(string $slug, string $modelClass, ?array $config = null): void`

Registers a model under a route slug.

If config is `null` and model exposes `getApiConfig()`, Pair uses model API config automatically.

### `getRegisteredResources(): array`

Returns all registered slugs.

### `getResourceConfig(string $slug): ?array`

Returns merged resource config for one slug.

### `__call(mixed $name, mixed $arguments): void`

Intercepts undefined actions and routes them to CRUD handler when action name matches a registered slug.

If slug is not registered, falls back to `ApiController::__call()` (`NOT_FOUND`).

## Internal behavior (important for consumers)

For list endpoints, CrudController applies:

* filters, sort, pagination via `QueryFilter`
* sparse fieldsets via `fields`
* includes via `include`

For create/update endpoints:

* requires JSON body
* applies validation rules if provided in config (`rules.create`, `rules.update`)
* maps only model bindable fields (`Model::getBinds()`)

For delete endpoints:

* checks optional `isDeletable()` on model
* returns `204` on success

## Resource transformation

If resource config defines `resource` class and it exists, Pair uses it to transform output.

Otherwise it falls back to `ActiveRecord::toArray()`.

## Example with rules and includes

```php
$this->crud('users', User::class, [
    'rules' => [
        'create' => [
            'email' => 'required|email',
            'name' => 'required|string|max:120'
        ],
        'update' => [
            'email' => 'email',
            'name' => 'string|max:120'
        ]
    ],
    'includes' => ['group', 'profile']
]);
```

See also: [API](API), [ApiController](ApiController), [QueryFilter](QueryFilter), [Resource](API).
