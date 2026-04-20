# Pair framework: CrudController

`Pair\Api\CrudController` extends [ApiController](ApiController) and auto-exposes REST-style CRUD endpoints for `ActiveRecord` models.

In Pair v4 the normal output path is explicit:

- use `readModel` for the preferred public response contract
- keep `resource` only as a migration bridge when needed
- do not rely on raw `ActiveRecord::toArray()` as the normal API contract

## Main method: `crud(string $slug, string $modelClass, ?array $config = null): void`

Register resources in `_init()`:

```php
<?php

namespace App\Modules\Api;

use Pair\Api\CrudController as BaseCrudController;
use App\Orm\Faq;
use App\Api\ReadModels\FaqReadModel;

class ApiController extends BaseCrudController {

	protected function _init(): void
	{
		parent::_init();
		$this->crud('faqs', Faq::class, [
			'readModel' => FaqReadModel::class,
		]);
	}
}
```

This generates the following endpoints for `faqs`:

- `GET /api/faqs`
- `GET /api/faqs/{id}`
- `POST /api/faqs`
- `PUT /api/faqs/{id}` and `PATCH /api/faqs/{id}`
- `DELETE /api/faqs/{id}`

If `$config` is `null` and the model exposes `getApiConfig()`, `CrudController` uses that model-level API configuration automatically.

## How each request is handled

### List endpoint: `GET /api/{slug}`

The list flow applies:

- filtering, sorting, searching, and pagination through [QueryFilter](QueryFilter)
- optional sparse fieldsets via `fields`
- optional includes via `include`

The response is sent through `ApiResponse::paginated()` using the configured read contract.

### Show endpoint: `GET /api/{slug}/{id}`

The show flow:

- loads the object with `find($id)`
- returns `NOT_FOUND` if it does not exist
- applies `fields` and `include` if requested and allowed
- maps the record through `readModel` or `resource`

### Create endpoint: `POST /api/{slug}`

The create flow:

- requires JSON content
- optionally validates against `rules.create`
- writes only properties that exist in the model binds
- returns the created resource with HTTP `201` using the configured explicit response contract

### Update endpoint: `PUT` or `PATCH /api/{slug}/{id}`

The update flow:

- requires JSON content
- optionally validates against `rules.update`
- updates only bindable properties
- returns the transformed resource after update

### Delete endpoint: `DELETE /api/{slug}/{id}`

The delete flow:

- loads the object
- calls `isDeletable()` when available
- returns `204` on success

## Response contracts

### Preferred: `readModel`

`readModel` should point to a readonly class implementing Pair's read-model contract.
This same contract can also be reused for HTML state when needed.

Example:

```php
$this->crud('users', \App\Orm\User::class, [
	'readModel' => \App\Api\ReadModels\UserReadModel::class,
]);
```

### Legacy bridge: `resource`

If a resource config defines a `resource` class and that class exists, `CrudController` still uses it.
This remains supported to keep migrations practical, but it is no longer the preferred Pair v4 design.

### Includes and related read models

When using includes, Pair v4 can also map related data through explicit read contracts:

```php
$this->crud('users', \App\Orm\User::class, [
	'readModel' => \App\Api\ReadModels\UserReadModel::class,
	'includes' => ['group'],
	'includeReadModels' => [
		'group' => \App\Api\ReadModels\GroupReadModel::class,
	],
]);
```

## OpenAPI behavior

OpenAPI generation now follows the same explicit contract.
When a CRUD resource defines `readModel`, the generated response schema is built from that read model instead of from the persistence class.
Write schemas still follow the persistence model and validation rules.

## High-value config keys

Common config keys used with `crud()`:

- `rules.create`
- `rules.update`
- `filterable`
- `sortable`
- `searchable`
- `defaultSort`
- `perPage`
- `maxPerPage`
- `includes`
- `readModel`
- `includeReadModels`
- `resource`

## Common pitfalls

- exposing internal fields in `filterable` or `sortable`
- forgetting `readModel` and falling back to a migration-only `resource`
- assuming includes are automatic without declaring them in config
- assuming persistence objects are still the intended public contract

See also: [API](API), [ApiController](ApiController), [ApiExposable](ApiExposable), [Upgrade-to-v4](Upgrade-to-v4), [SpecGenerator](SpecGenerator)
