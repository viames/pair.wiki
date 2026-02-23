# Pair framework: Textarea form control

`Pair\Html\FormControls\Textarea` renders multi-line text input.

## Main methods

* `rows(int $rowsNumber): self`
* `cols(int $columnsNumber): self`
* `value(string|int|float|DateTime|null $value): static`
* `render(): string`

## Implementation example

```php
$form->textarea('description')
    ->rows(6)
    ->cols(60)
    ->value('Initial text');
```

## Notes

* `value(...)` maps to textarea caption/content.
* Rendering includes common `FormControl` properties and attributes.

See also: [FormControl](FormControl), [Text](Text), [Form](Form).
