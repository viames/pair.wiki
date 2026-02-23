# Pair framework: Password

`Pair\Html\FormControls\Password` renders a password input.

## Main methods

* `render(): string`

## Implementation example

```php
$password = new \Pair\Html\FormControls\Password('password', ['required' => true]);
echo $password->render();
```

See also: [FormControl](FormControl), [Text](Text).
