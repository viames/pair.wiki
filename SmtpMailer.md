# Pair framework: SmtpMailer

`Pair\Services\SmtpMailer` is a `Mailer` implementation based on PHPMailer SMTP transport.

Install `phpmailer/phpmailer` in the application or extension that sends mail. The constructor validates configuration. The built-in transport checks the optional library at delivery time and reports a missing package through `PairException` with `ErrorCodes::MISSING_CONFIGURATION`. See the [mail contract](Integrations#shared-service-contracts).

## Main methods

* `setConfig(array $config): void`
* `checkConfig(): void`
* `send(array $recipients, string $subject, string $title, string $text, array $attachments = [], array $ccs = []): void`

## Required config keys

* `fromAddress`
* `fromName`
* `smtpHost`
* `smtpPort`
* when `smtpAuth=true`: `smtpUsername`, `smtpPassword`

Optional:

* `smtpSecure` (`ssl`/`tls`)
* `smtpDebug`
* `smtpAuth`

## Implementation example

```php
use Pair\Services\SmtpMailer;

$mailer = new SmtpMailer([
    'fromAddress' => 'noreply@example.com',
    'fromName' => 'Pair App',
    'smtpHost' => 'smtp.example.com',
    'smtpPort' => 587,
    'smtpSecure' => 'tls',
    'smtpAuth' => true,
    'smtpUsername' => 'smtp-user',
    'smtpPassword' => 'smtp-pass',
]);

$mailer->send(
    [['name' => 'John', 'email' => 'john@example.com']],
    'Welcome',
    'Welcome',
    'Thanks for joining.'
);
```

See also: [Mailer](Mailer), [SendMail](SendMail), [AmazonSes](AmazonSes).
