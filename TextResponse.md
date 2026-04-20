# Pair framework: TextResponse

`Pair\Http\TextResponse` is the explicit plain-text response object for Pair v4.

Use it when an endpoint must return raw text instead of JSON or HTML, for example webhook challenge handshakes.

## Constructor

### `new TextResponse(string $content, int $httpCode = 200, string $contentType = 'text/plain; charset=utf-8')`

Arguments:

* `content`: response body
* `httpCode`: HTTP status code
* `contentType`: response content type header

Example:

```php
use Pair\Http\TextResponse;

return new TextResponse('challenge-token');
```

## Notes

* `send()` sets the `Content-Type` header and the HTTP status code, then prints the text body.
* `TextResponse` implements `Pair\Http\ResponseInterface`, so it works with the same runtime dispatch path as `JsonResponse` and `PageResponse`.

See also: [API](API), [ApiController](ApiController), [Controller](Controller), [ApiErrorResponse](ApiErrorResponse).
