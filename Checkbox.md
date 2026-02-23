# Pair framework: Checkbox form control

`Pair\Html\FormControls\Checkbox` renders boolean checkbox input.

## Main methods

* `render(): string`
* `validate(): bool` (always true)

## Implementation example

```php
$form->checkbox('enabled')
    ->label('Enabled')
    ->value(true);
```

Rendered value is `1` when checked.

See also: [FormControl](FormControl), [Select](Select), [Form](Form).
