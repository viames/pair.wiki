# Pair framework: Progress

`Pair\Html\FormControls\Progress` renders an HTML `<progress>` element.

## Methods

* `max(int|float $maxValue): self`
* `render(): string`
* Inherited methods: `value()` and `caption()` from [FormControl](FormControl)

## Example

```php
$upload = (new \Pair\Html\FormControls\Progress('uploadProgress'))
    ->value(45)
    ->max(100)
    ->caption('45%');

echo $upload->render();
```

Streaming status bar:

```php
$sync = (new \Pair\Html\FormControls\Progress('sync'))
    ->value(12)
    ->max(24)
    ->caption('12/24 chunks');
```

See also: [Meter](Meter), [Number](Number), [FormControl](FormControl).
