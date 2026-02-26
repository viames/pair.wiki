# Pair framework: TelegramSender

`Pair\Services\TelegramSender` sends messages/photos and resolves user/chat metadata through Telegram Bot API.

## Constructor

### `__construct(?string $botToken = null)`

Uses provided token or configured default.

## Main methods

* `botTokenSet(): bool`
* `chatId(string $username): ?int`
* `username(int $chatId): ?string`
* `message(int $chatId, string $message, ?string $parseMode = null): void`
* `photo(int $chatId, string $imagePath, ?string $caption = null): void`
* `link(int $chatId): string`

## Implementation example

```php
use Pair\Services\TelegramSender;

$tg = new TelegramSender($botToken);

if ($tg->botTokenSet()) {
    $tg->message($chatId, 'Deployment completed', 'Markdown');
}
```

Photo example:

```php
$tg->photo($chatId, '/tmp/report.png', 'Daily report');
```

See also: [Logger](Logger), [ElkLogger](ElkLogger), [API](API).
