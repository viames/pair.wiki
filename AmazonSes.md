# Pair framework: AmazonSes

`Pair\Services\AmazonSes` sends email through AWS SES.

Install `daniel-zahariev/php-aws-ses` in the application or extension that sends mail. The constructor validates configuration. The built-in transport checks the optional library at delivery time and reports a missing package through `PairException` with `ErrorCodes::MISSING_CONFIGURATION`. See the [mail contract](Integrations#shared-service-contracts).

## Main methods

* `setConfig(array $config): void`
* `checkConfig(): void`
* `send(array $recipients, string $subject, string $title, string $text, array $attachments = [], array $ccs = []): void`

## Implementation example

```php
use Pair\Services\AmazonSes;

$ses = new AmazonSes($config);
$ses->checkConfig();
$ses->send(
    [['name' => 'John', 'email' => 'john@example.com']],
    'Order confirmed',
    'Order #123',
    'Thanks for your purchase.'
);
```

See also: [Mailer](Mailer), [SendMail](SendMail).
