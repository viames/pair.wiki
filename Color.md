# Pair framework: Color

`Pair\Html\FormControls\Color` renders an HTML color picker input.

## Main methods

* `render(): string`

## Implementation example

```php
$color = new \Pair\Html\FormControls\Color('themeColor');
$color->value('#0ea5e9');

echo $color->render();
```

See also: [FormControl](FormControl).
