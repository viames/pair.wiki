# Pair framework: AjaxException

`Pair\Exceptions\AjaxException` is specialized for AJAX request failures with JSON replies.

## Constructor behavior

`__construct(string $message, int $code = 0, ?Throwable $previous = null)`:

* logs error message
* preserves the message, numeric code and previous exception for the caller

## Static reply helper

### `AjaxException::reply(string $message, ?int $code = null, int $httpCode = 400): void`

* in production, replaces message with translated generic message
* sends `code` as a string and `error` as the message. An omitted or null code becomes `"0"`. The default HTTP status remains 400.

## Implementation example

```php
use Pair\Exceptions\AjaxException;

if (!$isValidRequest) {
    AjaxException::reply('Invalid request payload', 2001, 422);
}
```

See also: [ApiException](ApiException), [PairException](PairException), [Controller](Controller).
