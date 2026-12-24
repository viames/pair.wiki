# Pair framework: Month

`Pair\Html\FormControls\Month` renders `<input type="month">` with min/max helpers.

## Methods

* `min(string|DateTime $minValue): self`
* `max(string|DateTime $maxValue): self`
* `value(string|int|float|DateTime|null $value): static`
* `render(): string`

## Behavior

* `min()` and `max()` convert `DateTime` values to `Y-m`.
* `value(DateTime ...)` converts to `Y-m`.
* Assigning a `\DateTime` directly to `$control->min` or `$control->max` stores the same formatted string as the fluent setter. Assign `null` to clear the bound. The protected property types remain compatible with subclasses written for Pair 4.4.11.
* With `UTC_DATE` enabled, `value()` formats a copy of the `DateTime` in the current user's time zone. Guest forms use [`Application::getTimeZone()`](Application). The original object keeps its time zone.
* With `UTC_DATE` disabled, `value()` uses the object's own time zone. Strings pass through unchanged.

## Examples

```php
$billingMonth = (new \Pair\Html\FormControls\Month('billingMonth'))
    ->min('2026-01')
    ->max('2026-12')
    ->value('2026-02')
    ->required();

echo $billingMonth->render();
```

With `DateTime`:

```php
$period = (new \Pair\Html\FormControls\Month('period'))
    ->value(new DateTime('2026-08-19 10:30:00'));
```

See also: [Date](Date), [Datetime](Datetime), [FormControl](FormControl).
