# Pair framework: Color

`Pair\Html\FormControls\Color` renders `<input type="color">`.

## Methods

* `render(): string`
* Inherited methods from [FormControl](FormControl): `value()`, `id()`, `class()`, `title()`, `required()`, `disabled()`, `readonly()`.

## Example

```php
$color = (new \Pair\Html\FormControls\Color('themeColor'))
    ->value('#0ea5e9')
    ->title('Primary theme color');

echo $color->render();
```

## Notes

HTML color input expects hex-like values (`#RRGGBB`).

See also: [FormControl](FormControl), [Text](Text).
