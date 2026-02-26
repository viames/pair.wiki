# Pair framework: Image

`Pair\Html\FormControls\Image` renders `<input type="image">` (submit button with image source), not an `<img>` tag.

## Methods

* `render(): string`
* Inherited methods from [FormControl](FormControl): `value()`, `id()`, `class()`, `data()`, `title()`.

## Example

```php
$imgSubmit = (new \Pair\Html\FormControls\Image('searchByImage'))
    ->value('/assets/img/search-button.png')
    ->title('Search');

echo $imgSubmit->render();
```

## Notes

In HTML, `input[type=image]` typically uses `src`, while this control inherits `value` handling from `FormControl`.
Verify generated markup against your frontend expectations.

See also: [Button](Button), [File](File), [FormControl](FormControl).
