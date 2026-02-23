# Pair framework: FormControl

`Pair\Html\FormControl` is the abstract base class for all form inputs in Pair (`Text`, `Select`, `Textarea`, `Checkbox`, etc.).

It encapsulates value handling, attributes, validation-related metadata, and rendering.

## Core behavior

* constructor receives field name and optional attributes
* supports array-style names (`name[]`) via `arrayName()`
* supports fluent configuration methods
* subclasses implement/extend concrete rendering behavior

## Important methods

* `aria(string $name, string $value): static`
* `data(string $name, string $value): static` (via attributes helpers)
* `class(string|array $class): static`
* `autofocus(bool $autofocus = true): static`
* `caption(string $caption): static` (only for supported controls)
* `label(string $label): static`, `labelClass(string $class): static`
* `placeholder(string $placeholder): static`
* `required(bool $required = true): static`
* `disabled(bool $disabled = true): static`
* `readonly(bool $readonly = true): static`
* `pattern(string $pattern): static`
* `minLength(int $length): static`, `maxLength(int $length): static`
* `value(string|int|float|DateTime|null $value): static`
* `validate(): bool`
* `render(): string` (through subclass implementation)

## Implementation example

```php
use Pair\Html\Form;

$form = new Form('userForm');

$form->text('email')
    ->class('form-control')
    ->aria('label', 'Email')
    ->autofocus(true);
```

Array name example:

```php
$form->text('tags[]')->arrayName();
```

## Notes

* Unsupported method usage on specific control types can raise `AppException`.
* `__toString()` delegates to `render()`, so controls can be directly echoed.

See also: [Form](Form), [Upload](Upload), [Translator](Translator).

## Practical composition example

```php
$form = new \Pair\Html\Form('profileForm');

$form->text('fullName')
    ->label('Full name')
    ->placeholder('John Doe')
    ->required()
    ->minLength(2)
    ->maxLength(120)
    ->class(['form-control', 'form-control-lg']);

$form->email('email')
    ->label('Email')
    ->required()
    ->autofocus();

$form->checkbox('marketing')
    ->label('Receive updates')
    ->value(1);
```

## Validation note

`validate()` performs control-level validation. For complete form validation, combine control checks with model validation (`ActiveRecord::store()`/errors).
