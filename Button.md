# Pair framework: Button

`Pair\Html\FormControls\Button` renders configurable HTML buttons.

## Main methods

* `type(string $type): self`
* `formaction(string $url): static`
* `formenctype(string $type): static`
* `formmethod(string $method): static`
* `formnovalidate(bool $novalidate = true): static`
* `formtarget(string $target): static`
* `popovertarget(string $elementId): static`
* `popovertargetaction(string $action): static`
* `render(): string`, `validate(): bool`

## Implementation example

```php
$save = (new \Pair\Html\FormControls\Button('save'))
    ->type('submit')
    ->formaction('/orders/save')
    ->formmethod('post');

echo $save->render();
```

See also: [FormControl](FormControl), [Form](Form).
