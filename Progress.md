# Pair framework: Progress

`Pair\Html\FormControls\Progress` renders an HTML `<progress>` control.

## Main methods

* `max(int|float $maxValue): self`
* `render(): string`

## Implementation example

```php
$progress = (new \Pair\Html\FormControls\Progress('uploadProgress'))
    ->max(100)
    ->value(45);

echo $progress->render();
```

See also: [Meter](Meter).
