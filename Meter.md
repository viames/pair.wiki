# Pair framework: Meter

`Pair\Html\FormControls\Meter` renders an HTML `<meter>` control.

## Main methods

* `min(int|float $minValue): self`
* `max(int|float $maxValue): self`
* `low(int|float $lowValue): self`
* `high(int|float $highValue): self`
* `optimum(int|float $optimumValue): self`
* `render(): string`

## Implementation example

```php
$health = (new \Pair\Html\FormControls\Meter('health'))
    ->min(0)
    ->max(100)
    ->low(30)
    ->high(80)
    ->optimum(90)
    ->value(72);

echo $health->render();
```

See also: [Progress](Progress), [Number](Number).
