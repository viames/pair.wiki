# Pair framework: Search

`Pair\Html\FormControls\Search` renders `<input type="search">`.

## Methods

* `render(): string`
* Inherited methods from [FormControl](FormControl): `placeholder()`, `pattern()`, `minLength()`, `maxLength()`, `inputmode()`, `value()`, `validate()`.

## Examples

```php
$search = (new \Pair\Html\FormControls\Search('q'))
    ->placeholder('Search orders')
    ->minLength(2)
    ->maxLength(120)
    ->inputmode('search');

echo $search->render();
```

With explicit pattern:

```php
$skuSearch = (new \Pair\Html\FormControls\Search('sku'))
    ->pattern('^[A-Z0-9-]+$')
    ->placeholder('SKU code');
```

See also: [Text](Text), [Tel](Tel), [FormControl](FormControl).
