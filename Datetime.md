# Pair framework: Datetime

`Pair\Html\FormControls\Datetime` renders date-time inputs (`datetime-local` or custom `datetime`).

## Methods

* `datetimeFormat(string $format): self`
* `min(string|DateTime $minValue): self`
* `max(string|DateTime $maxValue): self`
* `value(string|int|float|DateTime|null $value): static`
* `render(): string`

## Behavior

* Default format is `Y-m-d\TH:i:s`.
* Rendered input type is:
  * `datetime` when `Post::usingCustomDatetimepicker()` is true
  * `datetime-local` otherwise
* Constructor may switch format from translation key `FORM_DATETIME_FORMAT` when custom picker is enabled.
* Assigning a `\DateTime` directly to `$control->min` or `$control->max` stores the same formatted string as the fluent setter. Assign `null` to clear the bound. The protected property types remain compatible with subclasses written for Pair 4.4.11.
* With `UTC_DATE` enabled, `value()` formats a copy of the `DateTime` in the current user's time zone. Guest forms use [`Application::getTimeZone()`](Application). The original object keeps its time zone.
* With `UTC_DATE` disabled, `value()` uses the object's own time zone. Strings pass through unchanged.

## Examples

```php
$publishedAt = (new \Pair\Html\FormControls\Datetime('publishedAt'))
    ->min('2026-01-01T00:00:00')
    ->max('2026-12-31T23:59:59')
    ->value(new DateTime('now'))
    ->required();

echo $publishedAt->render();
```

Custom format for custom picker:

```php
$eventAt = (new \Pair\Html\FormControls\Datetime('eventAt'))
    ->datetimeFormat('d/m/Y H:i')
    ->value(new DateTime('2026-05-20 09:30:00'));
```

See also: [Date](Date), [Time](Time), [FormControl](FormControl).
