# Pair framework: Select form control

`Pair\Html\FormControls\Select` renders single or multi select controls.

## Main methods

* `options(array|Collection $list, ?string $propertyValue = null, ?string $propertyText = null, ?array $propertyAttributes = null): self`
* `grouped(array $list): self`
* `empty(?string $text = null): self`
* `multiple(): self`
* `hasOptions(): bool`
* `render(): string`
* `validate(): bool`

## Implementation examples

Associative array options:

```php
$form->select('status')
    ->options(['draft' => 'Draft', 'published' => 'Published'])
    ->empty('Choose status');
```

Object list options:

```php
$form->select('countryId')
    ->options($countries, 'id', 'name');
```

Multiple select:

```php
$form->select('tags[]')->multiple()->options($tags, 'id', 'label');
```

See also: [FormControl](FormControl), [Checkbox](Checkbox), [Form](Form).
