# Pair framework: ObservabilityEvent

`Pair\Core\ObservabilityEvent` is a small immutable event object for non-span observability signals.

Pair uses it for warning/error log events so adapters can forward error signals to systems such as Sentry without changing the span contract.

## Fields

* `name`
* `level`
* `message`
* `correlationId`
* `timestamp`
* `attributes`

## Typical source

Applications usually do not instantiate this class directly. Use [`Observability::recordLogEvent(...)`](Observability) when a custom event should enter the same sanitized pipeline used by Pair logs.

```php
use Pair\Core\Observability;

Observability::recordLogEvent('warning', 'Payment retry scheduled', [
	'provider' => 'stripe',
]);
```

See also: [Observability](Observability), [ObservabilityEventAdapter](ObservabilityEventAdapter), [SentryObservabilityAdapter](SentryObservabilityAdapter).
