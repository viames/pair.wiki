# Pair framework: StripeGateway

`Pair\Services\StripeGateway` wraps common Stripe payment operations while keeping Stripe as an optional provider.

The Pair core does not require the Stripe SDK. Install it only in applications or extension packages that need payments:

```bash
composer require stripe/stripe-php
```

## Configuration

```ini
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
STRIPE_API_VERSION=
```

Keys:

* `STRIPE_SECRET_KEY` is required when the default SDK client is created.
* `STRIPE_WEBHOOK_SECRET` is required only for webhook signature verification.
* `STRIPE_API_VERSION` is optional. Pair passes it to the Stripe PHP SDK as `stripe_version`.

## Extension path

Pair v4 integrations should be registered explicitly. A Stripe package or application bootstrap can expose the gateway as the payments adapter:

```php
use Pair\Core\AdapterKeys;
use Pair\Core\Application;
use Pair\Services\StripeGateway;

$app = Application::getInstance();
$app->setAdapter(AdapterKeys::PAYMENTS, new StripeGateway());

$payments = $app->adapter(AdapterKeys::PAYMENTS, StripeGateway::class);
```

This keeps provider SDKs optional and avoids automatic discovery.

## Constructor

### `__construct(?object $client = null, ?string $webhookSecret = null)`

Creates the gateway with an injected Stripe-compatible client or a default `StripeClient` configured from `Env`.

Injecting a client is useful for tests or for extension packages that decorate the Stripe SDK.

## Main methods

* `createCheckoutSession(array $lineItems, string $successUrl, string $cancelUrl, array $options = []): string`
* `createHostedCheckoutSession(array $lineItems, string $successUrl, string $cancelUrl, array $options = []): array`
* `createEmbeddedCheckoutSession(array $lineItems, string $returnUrl, array $options = []): array`
* `createSubscriptionCheckoutSession(array $lineItems, string $successUrl, string $cancelUrl, array $options = []): array`
* `createCustomerPortalSession(string $customerId, string $returnUrl, array $options = []): string`
* `createPaymentIntent(int $amountInMinorUnits, string $currency, array $options = []): array`
* `capture(string $paymentIntentId, array $options = []): array`
* `refund(string $paymentIntentId, ?int $amountInMinorUnits = null, array $options = []): array`
* `constructWebhookEvent(string $payload, string $signature): Stripe\Event`
* `constructWebhookEventFromRequest(?string $payload = null, ?string $signature = null): Stripe\Event`
* `webhookResponse(string $payload, string $signature, array $handlers = [], ?callable $duplicateGuard = null): JsonResponse`
* `webhookResponseFromEvent(object $event, array $handlers = [], ?callable $duplicateGuard = null): JsonResponse`
* `toMinorUnits(int|float|string $amount, string $currency = 'eur'): int`

## Hosted Checkout

Use hosted Checkout when Stripe should own the payment page and redirect back to the application.

```php
use Pair\Http\JsonResponse;
use Pair\Services\StripeGateway;

$gateway = new StripeGateway();

$session = $gateway->createHostedCheckoutSession(
	[
		['price' => 'price_123', 'quantity' => 1],
	],
	'https://example.test/billing/success',
	'https://example.test/billing/cancel',
	[
		'metadata' => ['order_id' => 'order_123'],
		'idempotency_key' => 'checkout_order_123',
	]
);

return new JsonResponse([
	'checkout_url' => $session['url'],
]);
```

`createCheckoutSession()` is kept as the backward-compatible shortcut that returns only the hosted session URL.

## Embedded Checkout

Use embedded Checkout when the frontend renders Stripe Checkout inside the application.

```php
use Pair\Http\JsonResponse;
use Pair\Services\StripeGateway;

$gateway = new StripeGateway();

$session = $gateway->createEmbeddedCheckoutSession(
	[
		['price' => 'price_123', 'quantity' => 1],
	],
	'https://example.test/billing/return?session_id={CHECKOUT_SESSION_ID}',
	[
		'redirect_on_completion' => 'if_required',
		'idempotency_key' => 'embedded_order_123',
	]
);

return new JsonResponse([
	'client_secret' => $session['client_secret'],
]);
```

## Subscriptions

Use `createSubscriptionCheckoutSession()` for subscription prices. It forces Stripe Checkout `mode=subscription`.

```php
use Pair\Services\StripeGateway;

$gateway = new StripeGateway();

$session = $gateway->createSubscriptionCheckoutSession(
	[
		['price' => 'price_monthly_123', 'quantity' => 1],
	],
	'https://example.test/billing/success',
	'https://example.test/billing/cancel',
	[
		'customer' => 'cus_123',
		'idempotency_key' => 'subscription_customer_123',
	]
);
```

## Customer Portal

Use Customer Portal Sessions when customers need to manage payment methods, invoices, and subscriptions through Stripe.

```php
use Pair\Http\JsonResponse;
use Pair\Services\StripeGateway;

$gateway = new StripeGateway();

$portalUrl = $gateway->createCustomerPortalSession(
	'cus_123',
	'https://example.test/account',
	[
		'idempotency_key' => 'portal_customer_123',
	]
);

return new JsonResponse([
	'portal_url' => $portalUrl,
]);
```

## PaymentIntent with idempotency

Amounts must be expressed in minor units. For example, `4990` means `49.90 EUR`.

```php
use Pair\Services\StripeGateway;

$gateway = new StripeGateway();

$intent = $gateway->createPaymentIntent(
	StripeGateway::toMinorUnits('49.90', 'eur'),
	'eur',
	[
		'description' => 'Order #123',
		'metadata' => ['order_id' => 'order_123'],
		'idempotency_key' => 'payment_order_123',
	]
);
```

When no `idempotency_key` is provided for PaymentIntent, Checkout, or refund creation, Pair generates one for the Stripe request. Capture calls derive a stable key from the target PaymentIntent because this gateway only exposes full capture. Project code must pass a domain-specific deterministic key for retryable refund, order, invoice, or subscription operations.

Pass amounts to `toMinorUnits()` as strings when values come from decimal business data. The helper handles Stripe zero-decimal charge currencies such as `JPY` and rejects fractional charges for Stripe special cases such as `ISK`. If the rounded minor-unit amount would exceed `PHP_INT_MAX`, the helper throws `InvalidArgumentException`.

## Webhooks

A handler for the event type takes precedence over `*`. If neither is configured, Pair acknowledges the event. A selected non-null handler must be callable. Invalid values including `''`, `false` and `[]` raise `InvalidArgumentException` before acknowledgement.

Even with an injected payment client, event verification requires `stripe/stripe-php`. A missing webhook SDK raises a `PairException` naming the package.

Use `webhookResponse()` when the controller receives a raw payload and the `Stripe-Signature` header.

```php
use Pair\Services\StripeGateway;

$gateway = new StripeGateway();

return $gateway->webhookResponse(
	(string)file_get_contents('php://input'),
	(string)($_SERVER['HTTP_STRIPE_SIGNATURE'] ?? ''),
	[
		'checkout.session.completed' => function (object $event): void {
			$session = $event->data->object ?? null;

			if (!$session) {
				return;
			}

			// Persist domain-side payment state here.
		},
	],
	function (string $eventId, string $type, object $event): bool {
		// Return true only when this event was already processed atomically.
		return $processedStripeEvents->alreadyHandled($eventId, $type);
	}
);
```

`webhookResponse()` verifies the signature through Stripe before invoking a handler. Use `webhookResponseFromEvent()` only after the event has already been verified. If `$duplicateGuard` returns true, Pair acknowledges the webhook with `duplicate=true` and skips the handler.

## Operational notes

* Keep Stripe secrets in `.env`, never in Git.
* Store payment state in project tables, not inside the gateway.
* Use deterministic idempotency keys for retries tied to orders, invoices, or subscriptions.
* Webhook handlers should be safe to run more than once because Stripe may retry deliveries. Use `$duplicateGuard` with an atomic project-side store when handlers mutate payment state.
* Keep provider-specific domain mapping in application services instead of controllers.

## Stripe references

* [Checkout Sessions](https://docs.stripe.com/checkout/quickstart)
* [Embedded Checkout](https://docs.stripe.com/checkout/embedded/quickstart)
* [Customer Portal Sessions](https://docs.stripe.com/api/customer_portal/sessions/create)
* [Webhook signature verification](https://docs.stripe.com/webhooks#verify-events)
* [Idempotent requests](https://docs.stripe.com/api/idempotent_requests)

See also: [API](API), [Integrations](Integrations), [AdapterRegistry](AdapterRegistry), [Options](Options).
