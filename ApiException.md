# Pair framework: ApiException

`Pair\Exceptions\ApiException` is specialized for API request error handling.

## Constructor behavior

`__construct(string $message, int $code = 0, ?Throwable $previous = null)`:

* logs error message (prefers previous exception message when available)
* preserves the message, numeric code and previous exception for the caller

## Static reply helper

### `ApiException::reply(string $message, ?int $code = null, int $httpCode = 400): void`

* in production, replaces message with translated generic message
* sends `code` as a string and `error` as the message. An omitted or null code becomes `"0"`. The default HTTP status remains 400.

## Implementation example

```php
use Pair\Exceptions\ApiException;

if (!$token) {
    ApiException::reply('Missing token', 1001, 401);
}
```

See also: [AjaxException](AjaxException), [PairException](PairException), [API](API).
