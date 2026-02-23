# Pair framework: File

`Pair\Html\FormControls\File` renders file upload inputs with MIME helpers.

## Main methods

* `accept(string|array $mimeType): self`
* `acceptCategory(string $mimeCategory): self`
* `acceptCategories(array $mimeCategories): self`
* `capture(?string $cameraFacingMode = null): self`
* `render(): string`

## Implementation example

```php
$avatar = (new \Pair\Html\FormControls\File('avatar'))
    ->acceptCategory('image')
    ->capture('user');

echo $avatar->render();
```

See also: [Upload](Upload), [FormControl](FormControl).
