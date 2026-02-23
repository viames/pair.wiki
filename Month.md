# Pair framework: Month

`Pair\Html\FormControls\Month` renders an HTML month input.

## Main methods

* `min(string|DateTime $minValue): self`
* `max(string|DateTime $maxValue): self`
* `value(string|int|float|DateTime|null $value): static`
* `render(): string`

## Implementation example

```php
$billingMonth = (new \Pair\Html\FormControls\Month('billingMonth'))
    ->min('2026-01')
    ->max('2026-12')
    ->value('2026-02');

echo $billingMonth->render();
```

See also: [Date](Date).
