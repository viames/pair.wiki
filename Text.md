# Pair framework: Text form control

`Pair\Html\FormControls\Text` is the standard text input control.

## Main method

### `render(): string`

Renders an `<input type="text">` using base `FormControl` attribute/value handling.

## Implementation example

```php
$form->text('title')
    ->class('form-control')
    ->placeholder('Title');
```

See also: [FormControl](FormControl), [Form](Form), [Textarea](Textarea).
