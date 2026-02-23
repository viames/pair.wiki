# Pair framework: Tel

`Pair\Html\FormControls\Tel` renders a telephone input field.

## Main methods

* `render(): string`

## Implementation example

```php
$phone = new \Pair\Html\FormControls\Tel('phone', ['placeholder' => '+1 555 123 4567']);
echo $phone->render();
```

See also: [Text](Text), [FormControl](FormControl).
