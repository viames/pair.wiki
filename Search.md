# Pair framework: Search

`Pair\Html\FormControls\Search` renders a search input field.

## Main methods

* `render(): string`

## Implementation example

```php
$search = new \Pair\Html\FormControls\Search('q', ['placeholder' => 'Search orders']);
echo $search->render();
```

See also: [Text](Text), [FormControl](FormControl).
