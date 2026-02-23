# Pair framework: Hidden

`Pair\Html\FormControls\Hidden` renders hidden form fields.

## Main methods

* `render(): string`

## Implementation example

```php
$csrf = new \Pair\Html\FormControls\Hidden('csrfToken');
$csrf->value($token);

echo $csrf->render();
```

See also: [FormControl](FormControl).
