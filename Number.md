# Pair framework: Number

`Pair\Html\FormControls\Number` renders numeric inputs with step/range support and numeric validation.

## Methods

* `step(int|float $value): self`
* `min(int|float $minValue): self`
* `max(int|float $maxValue): self`
* `render(): string`
* `validate(): bool`

## Behavior

* During rendering, locale is temporarily set to `en_US` for numeric formatting, then restored.
* Supports inherited `minLength()` and `maxLength()` attributes.
* `validate()` checks:
  * required numeric value when `required()` is set
  * min/max bounds
  * minLength/maxLength length checks

## Examples

Integer quantity:

```php
$qty = (new \Pair\Html\FormControls\Number('quantity'))
    ->required()
    ->min(1)
    ->max(999)
    ->step(1)
    ->value(2);
```

Decimal amount:

```php
$amount = (new \Pair\Html\FormControls\Number('amount'))
    ->min(0.01)
    ->step(0.01)
    ->value(15.75);
```

## Notes

`validate()` uses truthy checks for `min`/`max` in code (`if ($this->min ...)`). If you set `min(0)` or `max(0)`, those specific checks may not run as expected.

See also: [Meter](Meter), [Progress](Progress), [FormControl](FormControl).
