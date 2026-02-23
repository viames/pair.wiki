# Pair framework: Pagination

`Pair\Html\Pagination` renders page navigation based on total item count and current page.

## Core properties (via magic)

* `page` (1-based)
* `perPage`
* `count` (total items)
* derived: `start`, `limit`, `pages`

## Main method

### `render(): string`

Returns pagination HTML with page links generated through `Router::getPageUrl(...)`.

## Implementation example

```php
$pagination = new \Pair\Html\Pagination();
$pagination->page = 3;
$pagination->perPage = 20;
$pagination->count = 182;

$start = $pagination->start; // SQL offset
$limit = $pagination->limit;

echo $pagination->render();
```

## Notes

* If `count` is empty or there is only one page (and `hideEmpty=true`), render returns empty string.
* It shows first/last arrows and a sliding page window around current page.

See also: [Router](Router), [Query](Query), [Database](Database).
