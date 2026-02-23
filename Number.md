# Pair framework: Number

`Pair\Html\FormControls\Number` renders numeric inputs with range and step constraints.

## Main methods

* `step(int|float $value): self`
* `min(int|float $minValue): self`
* `max(int|float $maxValue): self`
* `render(): string`
* `validate(): bool`

## Implementation example

```php
$qty = (new \Pair\Html\FormControls\Number('quantity'))
    ->min(1)
    ->max(999)
    ->step(1)
    ->value(2);

echo $qty->render();
```

See also: [FormControl](FormControl), [Range](FormControl).
