# Pair framework: Toggle

`Pair\Html\FormControls\Toggle` renders a boolean switch-style control.

## Main methods

* `suppressLabel(bool $suppress = true): self`
* `render(): string`

## Implementation example

```php
$enabled = (new \Pair\Html\FormControls\Toggle('enabled'))
    ->value(1)
    ->suppressLabel(false);

echo $enabled->render();
```

## Notes

* Requires project CSS to render as a visual toggle switch.

See also: [Checkbox](Checkbox), [FormControl](FormControl).
