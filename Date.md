# Pair framework: Date

`Pair\Html\FormControls\Date` renders a date input with format and range helpers.

## Main methods

* `dateFormat(string $format): self`
* `min(string|DateTime $minValue): self`
* `max(string|DateTime $maxValue): self`
* `value(string|int|float|DateTime|null $value): static`
* `render(): string`

## Implementation example

```php
$start = (new \Pair\Html\FormControls\Date('startDate'))
    ->dateFormat('Y-m-d')
    ->min('2026-01-01')
    ->max('2026-12-31')
    ->value('2026-02-23');

echo $start->render();
```

See also: [Datetime](Datetime), [Time](Time).
