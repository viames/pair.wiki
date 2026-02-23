# Pair framework: Email

`Pair\Html\FormControls\Email` renders an email input with validation support.

## Main methods

* `render(): string`
* `validate(): bool`

## Implementation example

```php
$email = new \Pair\Html\FormControls\Email('email', ['required' => true]);
$email->value('hello@example.com');

if (!$email->validate()) {
    throw new RuntimeException('Invalid email address');
}
```

See also: [FormControl](FormControl), [Text](Text).
