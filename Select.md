# Pair framework: Select

`Pair\Html\FormControls\Select` renders single or multiple `<select>` controls, with flat options or optgroups.

## Methods

* `hasOptions(): bool`
* `options(array|Collection $list, ?string $propertyValue = null, ?string $propertyText = null, ?array $propertyAttributes = null): self`
* `grouped(array $list): self`
* `empty(?string $text = null): self`
* `multiple(): self`
* `value(string|int|float|DateTime|array|null $value): static`
* `render(): string`
* `validate(): bool`

## Option sources

`options(...)` supports two patterns:

* associative arrays, for example `['draft' => 'Draft']`
* object collections, for example list of entities with properties like `id` and `name`

For object lists, pass `propertyValue` and `propertyText`:

```php
->options($countries, 'id', 'name')
```

If `propertyText` ends with `()`, Pair calls that method on each object.

## Grouped options

`grouped(...)` expects a two-level structure where each top-level item contains:

* group label (`group`)
* options list (`list`) with option objects (`value`, `text`, optional `attributes`)

## Empty option

`empty()` prepends a blank option. If no text is provided, translation key `SELECT_NULL_VALUE` is used.

## Multiple values

`multiple()` adds the `multiple` attribute.
For posted arrays, use a name ending in `[]` (or call inherited `arrayName()`) and pass array value via `value([...])`.

## Validation behavior

* if required and value is empty, validation fails
* if options list exists, value must match one allowed option
* if optional + empty option + empty value, validation passes
* with empty options list and non-required field, validation passes

## Examples

Associative array:

```php
$status = (new \Pair\Html\FormControls\Select('status'))
    ->options(['draft' => 'Draft', 'published' => 'Published'])
    ->empty('Select status')
    ->required();
```

Collection with custom attributes:

```php
$country = (new \Pair\Html\FormControls\Select('countryId'))
    ->options($countries, 'id', 'name', ['iso2'])
    ->value(39);
```

Multiple tags:

```php
$tags = (new \Pair\Html\FormControls\Select('tags[]'))
    ->multiple()
    ->options($allTags, 'id', 'label')
    ->value([3, 7, 12]);
```

## Notes

`validate()` checks against the control's internal list. If you generate complex grouped structures, verify validation behavior in your specific data shape.

See also: [Checkbox](Checkbox), [Toggle](Toggle), [FormControl](FormControl), [Form](Form).
