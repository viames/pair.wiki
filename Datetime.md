# Pair framework: Datetime

`Pair\Html\FormControls\Datetime` renders a date-time input control.

## Main methods

* `datetimeFormat(string $format): self`
* `min(string|DateTime $minValue): self`
* `max(string|DateTime $maxValue): self`
* `value(string|int|float|DateTime|null $value): static`
* `render(): string`

## Implementation example

```php
$publishedAt = (new \Pair\Html\FormControls\Datetime('publishedAt'))
    ->datetimeFormat('Y-m-d H:i')
    ->value(new DateTimeImmutable('now'));

echo $publishedAt->render();
```

See also: [Date](Date), [Time](Time).
