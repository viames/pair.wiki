# Pair framework: Tel

`Pair\Html\FormControls\Tel` renders `<input type="tel">`.

## Methods

* `render(): string`
* Inherited methods from [FormControl](FormControl): `placeholder()`, `pattern()`, `minLength()`, `maxLength()`, `inputmode()`, `value()`, `validate()`.

## Examples

```php
$phone = (new \Pair\Html\FormControls\Tel('phone'))
    ->placeholder('+1 555 123 4567')
    ->pattern('^[+0-9()\-\s]{6,20}$')
    ->inputmode('tel')
    ->required();

echo $phone->render();
```

Office extension field:

```php
$ext = (new \Pair\Html\FormControls\Tel('extension'))
    ->maxLength(6)
    ->pattern('^[0-9]{1,6}$');
```

See also: [Text](Text), [Search](Search), [FormControl](FormControl).
