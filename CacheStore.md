# Pair framework: CacheStore

`Pair\Cache\CacheStore` is the backend contract used by [`Cache`](Cache) and [`Idempotency`](Idempotency). Implement it to provide an application-owned cache store without changing the facade.

## Contract

| Method | Behavior |
| --- | --- |
| `get(string $key, mixed $default = null): mixed` | Returns a cached value or the fallback when missing or expired. |
| `set(string $key, mixed $value, ?int $ttlSeconds = null): bool` | Stores a serializable value; `null` means no expiration. |
| `has(string $key): bool` | Checks whether a live entry exists. |
| `delete(string $key): bool` | Deletes one entry. |
| `clear(): bool` | Clears entries owned by this store. |

Built-in implementations are `FileCacheStore`, `ApcuCacheStore`, and `RedisCacheStore`. See [Cache](Cache) for driver configuration and extension requirements.

A `FileCacheStore` entry with an explicit `null` value is a hit. A serialized row missing its value field is a miss. In that case `has()` returns false and `get()` returns the supplied fallback.

## Register a store

```php
use Pair\Cache\Cache;
use Pair\Cache\FileCacheStore;

Cache::setStore(new FileCacheStore(TEMP_PATH . 'application-cache'));
```

Registering a store under `AdapterKeys::CACHE` only makes it available through the adapter registry; call `Cache::setStore($store)` to select it for the facade. `Idempotency::setStore($store)` configures idempotency separately; it does not automatically use the facade's selected store.

The interface has no atomic compare-and-set, increment, or sliding-window operations. Use [`RateLimiter`](RateLimiter) for concurrent request throttling rather than combining `get()` and `set()` yourself.

See also: [Cache](Cache), [Idempotency](Idempotency), [AdapterKeys](AdapterKeys), [AdapterRegistry](AdapterRegistry).
