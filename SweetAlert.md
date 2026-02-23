# Pair framework: SweetAlert

`Pair\Html\SweetAlert` generates JavaScript for SweetAlert2 modals.

## Constructor

```php
new SweetAlert(string $title, string $text, ?string $icon = null)
```

Valid icons: `info`, `success`, `error`, `warning`, `question`.

## Fluent methods

* `confirm(string $text, ?string $callback = null, ?string $buttonColor = null)`
* `cancel(string $text, ?string $callback = null, ?string $buttonColor = null)`
* `deny(string $text, ?string $callback = null, ?string $buttonColor = null)`
* `input(string $type)`
* `outsideClick(bool $allowOutsideClick)`
* `loader(bool $showLoaderOnConfirm)`
* `preConfirm(string $callback)`
* `didRender(string $callback)`
* `render(): string`

## Implementation example

```php
$modal = (new \Pair\Html\SweetAlert('Delete user', 'This action cannot be undone', 'warning'))
    ->confirm('Delete', 'deleteUser()', '#d33')
    ->cancel('Cancel');

echo $modal->render();
```

Controller helper example:

```php
$this->modal('Saved', 'User updated', 'success')->confirm('OK');
```

See also: [IziToast](IziToast), [AppTrait](AppTrait), [Application](Application).
