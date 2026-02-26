# Pair framework: Password

`Pair\Html\FormControls\Password` renders `<input type="password">`.

## Methods

* `render(): string`
* Inherited methods from [FormControl](FormControl): `required()`, `minLength()`, `maxLength()`, `pattern()`, `placeholder()`, `value()`, `validate()`.

## Examples

```php
$password = (new \Pair\Html\FormControls\Password('password'))
    ->required()
    ->minLength(12)
    ->maxLength(128)
    ->placeholder('At least 12 characters');

echo $password->render();
```

```php
$pin = (new \Pair\Html\FormControls\Password('pin'))
    ->pattern('^[0-9]{6}$')
    ->maxLength(6);
```

See also: [Text](Text), [Email](Email), [FormControl](FormControl).
