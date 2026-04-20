# Pair framework: generator

Pair v4 ships a small CLI entrypoint at `bin/pair`.

The generator is intentionally simple: it writes explicit files, avoids hidden discovery, and does not overwrite user-edited files unless `--force` is provided.

## Commands

### `pair make:module <name>`

Creates a Pair v4 web module:

```sh
vendor/bin/pair make:module orders
```

Generated files:

* `modules/orders/controller.php`
* `modules/orders/classes/OrdersDefaultPageState.php`
* `modules/orders/layouts/default.php`

Optional flags:

* `--with-js` adds `modules/orders/assets/orders.js`
* `--with-test` adds a PHPUnit skeleton under `tests/Unit/Modules/`
* `--path=/absolute/app/path` targets another application directory
* `--force` replaces existing generated files

Generated layouts stay mostly HTML and read only from the typed `$state` object.

### `pair make:api <name>`

Creates a minimal API module controller:

```sh
vendor/bin/pair make:api api
```

Generated file:

* `modules/api/controller.php`

The controller extends `Pair\Api\CrudController` and includes a `healthAction()` returning an explicit JSON response.

### `pair make:crud <name> --table=<table>`

Creates a CRUD model and read model skeleton:

```sh
vendor/bin/pair make:crud order --table=orders --fields=id,customer_id,total_amount
```

Generated files:

* `models/Order.php`
* `classes/OrderReadModel.php`

`--fields` is optional. When omitted, the generator starts with `id` only so the skeleton is safe and minimal.

The generated model:

* extends `Pair\Orm\ActiveRecord`
* uses `Pair\Api\ApiExposable`
* declares `readModel`
* declares explicit `getBinds()`

The generated read model:

* implements `Pair\Data\ReadModel`
* implements `Pair\Data\MapsFromRecord`
* exports an explicit array shape

## Naming rules

Module and API names are restricted to lowercase letters and numbers because Pair's current module controller resolution expects simple module names.

Examples:

* valid: `orders`, `api`, `crm2`
* invalid: `order-items`, `order_items`

Use folder or route aliases outside the generator if the application needs more complex URLs.

## Overwrite behavior

If a target file already exists:

* identical content is reported as unchanged
* different content blocks the command
* `--force` intentionally replaces it

This protects manual edits and keeps the generator safe to re-run.

See also: [Controller](Controller), [View](View), [API](API), [CrudController](CrudController), [RequestData](RequestData).
