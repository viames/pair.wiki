# Pair framework: Email

`Pair\Html\FormControls\Email` renders `<input type="email">` with additional server-side required-email validation.

## Methods

* `render(): string`
* `validate(): bool`
* Inherited methods from [FormControl](FormControl): `required()`, `minLength()`, `maxLength()`, `pattern()`, `placeholder()`, `value()`.

## Validation behavior

`validate()` logic is:

* if field is `required`, value must pass `FILTER_VALIDATE_EMAIL`
* then default `FormControl` validation runs (`required`, `minLength`, `maxLength`)

## Examples

Required email:

```php
$email = (new \Pair\Html\FormControls\Email('email'))
    ->required()
    ->placeholder('name@example.com')
    ->maxLength(190);

if (!$email->validate()) {
    // handle validation error
}
```

Optional email field with pattern:

```php
$backup = (new \Pair\Html\FormControls\Email('backupEmail'))
    ->pattern('^[^\s@]+@example\.com$');
```

See also: [Url](Url), [Text](Text), [FormControl](FormControl).
