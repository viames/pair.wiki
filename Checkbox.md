# Pair framework: Checkbox

`Pair\Html\FormControls\Checkbox` renders a boolean checkbox input.

## Methods

* `render(): string`
* `validate(): bool`
* Inherited methods from [FormControl](FormControl): `label()`, `value()`, `id()`, `class()`, `data()`, `aria()`, `required()`.

## Behavior

* HTML output is `<input type="checkbox" value="1">`.
* If value is truthy, `checked="checked"` is rendered.
* `validate()` always returns `true`.

## Example

```php
$enabled = (new \Pair\Html\FormControls\Checkbox('enabled'))
    ->label('Enabled')
    ->value(true)
    ->class('form-check-input');

echo $enabled->render();
```

## Notes

Use server-side logic to interpret missing checkbox keys on submit (unchecked checkboxes are not posted by browsers).

See also: [Toggle](Toggle), [Select](Select), [FormControl](FormControl).
