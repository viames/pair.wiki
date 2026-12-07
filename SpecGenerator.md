# Pair framework: SpecGenerator

`Pair\Api\OpenApi\SpecGenerator` builds an OpenAPI 3.1 specification from Pair CRUD resources plus optional custom endpoints.

## When to use

Use `SpecGenerator` when you need machine-readable API docs for SDK generation, contract review, and client integration.

## Constructor

```php
$spec = new \Pair\Api\OpenApi\SpecGenerator('My API', '1.0.0');
```

## Main methods

### Metadata

* `setDescription(string $description): void`
* `addContact(string $name, ?string $email = null, ?string $url = null): void`
* `addLicense(string $name, ?string $url = null): void`

### Server/tags/security

* `addServer(string $url, string $description = ''): void`
* `addTag(string $name, string $description = ''): void`
* `addSecurityScheme(string $name, string $type, array $config = []): void`

### Paths/resources

* `addPath(string $path, string $method, array $operation): void`
* `addCrudResources(CrudController $controller, string $basePath = '/api'): void`
* `addMobileAuthPaths(string $basePath = '/api'): void`
* `addSchema(string $name, array $schema): void`

### Output

* `build(): array`
* `toJson(int $options = JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES): string`

## Implementation example

```php
use Pair\Api\OpenApi\SpecGenerator;

$spec = new SpecGenerator('Pair App API', '1.0.0');
$spec->setDescription('Public REST API');
$spec->addServer('https://api.example.com', 'Production');
$spec->addContact('API Team', 'api@example.com');
$spec->addLicense('MIT', 'https://opensource.org/licenses/MIT');
$spec->addSecurityScheme('bearerAuth', 'http', ['scheme' => 'bearer']);

// from CrudController instance
$spec->addCrudResources($apiController, '/api/v1');

// standard Pair mobile auth contract
$spec->addMobileAuthPaths('/api/v1');

// reusable custom component schema
$spec->addSchema('OrderSummary', [
    'type' => 'object',
    'properties' => [
        'id' => ['type' => 'integer'],
        'total' => ['type' => 'number'],
    ],
]);

// custom endpoint
$spec->addPath('/api/v1/orders/summary', 'get', [
    'summary' => 'Read the order summary',
    'responses' => [
        '200' => ['description' => 'Success'],
        '401' => ['description' => 'Unauthorized'],
    ]
]);

$json = $spec->toJson();
```

## Notes

* CRUD paths are auto-generated per registered slug.
* `addMobileAuthPaths()` adds the [mobile session and passkey endpoints](Mobile-auth-app-setup#3-expose-the-standard-api-module), their schemas and `bearerAuth`.
* `addSchema()` registers reusable component schemas that are merged with generated CRUD schemas.
* Components include schemas from `SchemaGenerator`, which caches generated schema metadata per generator instance.
* CRUD resource config is consumed through `CrudResourceConfig`, so OpenAPI defaults match runtime CRUD defaults.
* Security schemes are added under `components.securitySchemes`.

## Frequent usage recipes

### Add multiple environments

```php
$spec->addServer('https://api.example.com', 'Production');
$spec->addServer('https://staging-api.example.com', 'Staging');
```

### Add bearer security globally in operations

```php
$spec->addSecurityScheme('bearerAuth', 'http', [
    'scheme' => 'bearer',
    'bearerFormat' => 'JWT'
]);
```

### Export to JSON and YAML

```php
file_put_contents(APPLICATION_PATH . '/public/openapi.json', $spec->toJson());
```

For YAML, pass `$spec->build()` to your application's YAML serializer.

## Common pitfalls

* Forgetting to include custom non-CRUD endpoints.
* Drift between validation rules and documented request schemas.
* Publishing specs without environment-appropriate server URLs.

See also: [SchemaGenerator](SchemaGenerator), [CrudController](CrudController), [CrudResourceConfig](CrudResourceConfig), [API](API).
