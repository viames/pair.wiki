# Pair framework: Time

`Pair\Html\FormControls\Time` renders an HTML time input.

## Main methods

* `min(string|DateTime $minValue): self`
* `max(string|DateTime $maxValue): self`
* `value(string|int|float|DateTime|null $value): static`
* `render(): string`

## Implementation example

```php
$meeting = (new \Pair\Html\FormControls\Time('meetingTime'))
    ->min('09:00')
    ->max('18:00')
    ->value('10:30');

echo $meeting->render();
```

See also: [Date](Date), [Datetime](Datetime).
