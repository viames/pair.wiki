# Pair framework: Url

`Pair\Html\FormControls\Url` renders `<input type="url">` with required-URL validation.

## Methods

* `render(): string`
* `validate(): bool`
* Inherited methods from [FormControl](FormControl): `required()`, `minLength()`, `maxLength()`, `pattern()`, `placeholder()`, `value()`.

## Validation behavior

`validate()` logic is:

* if field is `required`, value must pass `FILTER_VALIDATE_URL`
* then default `FormControl` checks run (`required`, `minLength`, `maxLength`)

## Examples

Required website URL:

```php
$website = (new \Pair\Html\FormControls\Url('website'))
    ->required()
    ->placeholder('https://example.com')
    ->maxLength(255);

if (!$website->validate()) {
    // handle invalid URL
}
```

Optional URL constrained to https:

```php
$source = (new \Pair\Html\FormControls\Url('sourceUrl'))
    ->pattern('^https://.+$');
```

See also: [Email](Email), [Text](Text), [FormControl](FormControl).
