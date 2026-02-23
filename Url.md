# Pair framework: Url

`Pair\Html\FormControls\Url` renders URL input fields with validation support.

## Main methods

* `render(): string`
* `validate(): bool`

## Implementation example

```php
$website = new \Pair\Html\FormControls\Url('website');
$website->value('https://example.com');

if (!$website->validate()) {
    throw new RuntimeException('Invalid URL');
}
```

See also: [Email](Email), [Text](Text), [FormControl](FormControl).
