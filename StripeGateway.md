# Pair framework: StripeGateway

`Pair\Services\StripeGateway` wraps common Stripe payment operations.

## Constructor

### `__construct(?StripeClient $client = null)`

Creates gateway with injected Stripe client or default configured client.

## Main methods

* `createPaymentIntent(int $amountInMinorUnits, string $currency, array $options = []): array`
* `capture(string $paymentIntentId): array`
* `refund(string $paymentIntentId, ?int $amountInMinorUnits = null): array`
* `createCheckoutSession(array $lineItems, string $successUrl, string $cancelUrl, array $options = []): string`
* `constructWebhookEvent(string $payload, string $signature): Stripe\Event`
* `toMinorUnits(float $amount): int` (static helper)

## Implementation examples

Create payment intent:

```php
use Pair\Services\StripeGateway;

$gateway = new StripeGateway();
$intent = $gateway->createPaymentIntent(StripeGateway::toMinorUnits(49.90), 'eur');
```

Webhook verification:

```php
$event = $gateway->constructWebhookEvent($payload, $signatureHeader);
```

Refund:

```php
$gateway->refund($paymentIntentId);
```

See also: [API](API), [Options](Options).
