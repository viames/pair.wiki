# Pair framework: CrudResourceMetadata

`Pair\Api\CrudResourceMetadata` caches normalized CRUD metadata for model classes that expose `apiConfig()`.

It is a small process-local cache used by `ApiExposable` so repeated calls to `getCrudResourceConfig()`, `getApiConfig()`, and helper predicates do not rebuild the same `CrudResourceConfig` object repeatedly.

---

## Main methods

### `CrudResourceMetadata::configFor(string $modelClass): CrudResourceConfig`

Returns the normalized CRUD resource config for a model class.

```php
use Pair\Api\CrudResourceMetadata;

$config = CrudResourceMetadata::configFor(\App\Models\Faq::class);
```

If the class defines `apiConfig()`, the returned object is built from that config. Otherwise Pair returns conservative CRUD defaults.

---

### `CrudResourceMetadata::clear(?string $modelClass = null): void`

Clears cached CRUD metadata.

Invalidate one model class:

```php
CrudResourceMetadata::clear(\App\Models\Faq::class);
```

Invalidate every cached model config:

```php
CrudResourceMetadata::clear();
```

Use explicit invalidation in tests, module generators, or long-running commands that modify model API metadata and keep running in the same PHP process.

---

## Notes

- This cache is process-local and starts empty in a fresh PHP process.
- It stores normalized framework metadata, not application data.
- Runtime behavior is defined by PHP code and config arrays, not by comments or docblocks.

See also: [ApiExposable](ApiExposable), [CrudResourceConfig](CrudResourceConfig), [CrudController](CrudController).
