# Pair framework: Text

`Pair\Html\FormControls\Text` is the standard single-line text input (`<input type="text">`).

## Methods

* `render(): string`
* Inherited methods from [FormControl](FormControl):
  * `label()`, `description()`, `labelClass()`
  * `required()`, `readonly()`, `disabled()`
  * `placeholder()`, `pattern()`, `minLength()`, `maxLength()`, `inputmode()`
  * `id()`, `class()`, `data()`, `aria()`, `title()`, `form()`
  * `value()`, `validate()`

## Examples

Simple required title:

```php
$title = (new \Pair\Html\FormControls\Text('title'))
    ->label('Title')
    ->required()
    ->minLength(3)
    ->maxLength(120)
    ->placeholder('Insert title');
```

Slug-like input:

```php
$slug = (new \Pair\Html\FormControls\Text('slug'))
    ->pattern('^[a-z0-9-]+$')
    ->inputmode('text')
    ->placeholder('my-page-slug');
```

## Validation

Uses base `FormControl::validate()` (`required`, `minLength`, `maxLength`).

See also: [Textarea](Textarea), [Search](Search), [FormControl](FormControl), [Form](Form).
