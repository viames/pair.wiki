# Pair framework: Toggle

`Pair\Html\FormControls\Toggle` renders a switch-like checkbox control with optional inline label.

## Methods

* `suppressLabel(bool $suppress = true): self`
* `render(): string`
* Inherited methods from [FormControl](FormControl): `label()`, `labelClass()`, `value()`, `id()`, `class()`, `data()`, `aria()`.

## Render structure

Output structure is:

* wrapper `<label class="toggle">`
* internal `<input type="checkbox" value="1">`
* `<span class="track">` for visual track
* optional `<span class="...">Label</span>` unless suppressed

## Examples

Default with label:

```php
$enabled = (new \Pair\Html\FormControls\Toggle('enabled'))
    ->label('Enabled')
    ->value(1);

echo $enabled->render();
```

Icon-only toggle:

```php
$darkMode = (new \Pair\Html\FormControls\Toggle('darkMode'))
    ->suppressLabel(true)
    ->value(0)
    ->data('setting', 'dark-mode');
```

## Notes

This control requires frontend CSS (class names `toggle`, `track`, and optional label class) to look like a real switch.

See also: [Checkbox](Checkbox), [Button](Button), [FormControl](FormControl).
