# Pair framework: UiRenderer

`Pair\Html\UiRenderer` is the renderer contract behind `Application::uiFramework(...)` and [UiTheme](UiTheme).

Pair ships three renderers:

- `Pair\Html\UiRenderers\NativeUiRenderer`
- `Pair\Html\UiRenderers\BootstrapUiRenderer`
- `Pair\Html\UiRenderers\BulmaUiRenderer`

Native HTML remains the default.

## Register a renderer

Registering a renderer instance works when bootstrap code already needs to build the renderer:

```php
use Pair\Html\UiRenderers\NativeUiRenderer;
use Pair\Html\UiTheme;

final class TailwindRenderer extends NativeUiRenderer {

    public function name(): string {
        return 'tailwind';
    }

    public function alertClass(string $variant = 'primary'): string {
        return 'rounded border p-4';
    }

}

UiTheme::registerRenderer(new TailwindRenderer());
Application::getInstance()->uiFramework('tailwind');
```

When the renderer can be built without constructor arguments, prefer class registration so the class is autoloaded only if that UI framework is selected:

```php
UiTheme::registerRendererClass('tailwind', TailwindRenderer::class);
Application::getInstance()->uiFramework('tailwind');
```

Renderers can be registered directly in bootstrap code or by a manual [`RuntimeExtensionInterface`](RuntimeExtensionInterface). Pair does not auto-discover UI renderer packages.

## What renderers own

Renderers centralize UI-framework-specific helper output:

- control classes
- label classes
- label help tooltip markup
- select wrappers
- alert and badge classes
- alignment helpers
- pagination markup
- optional LogBar chrome classes and breakpoint support through [UiLogBarRenderer](UiLogBarRenderer)

This keeps `Form`, `FormControl`, `Pagination`, and `Utilities::showNoDataAlert()` on one stable API while Bootstrap, Bulma, native HTML, and future renderers differ only behind the renderer contract.

Built-in renderers are lazy-loaded. Selecting `native` does not load Bootstrap or Bulma renderer classes, and selecting `bootstrap` does not load the Bulma renderer class.

## Subclassing `NativeUiRenderer`

Custom renderers often extend `Pair\Html\UiRenderers\NativeUiRenderer` and override only framework-specific classes or markup.

`NativeUiRenderer` includes a protected `translatedAttribute()` helper for translated strings that are printed inside HTML attributes.
It escapes the translated result with `htmlspecialchars()` and delegates placeholder formatting to `Translator::safeDo()`, so it accepts the same placeholder values: a single `string`, `Stringable`, `int`, or `float`, or an array for multiple placeholders.

## Compatibility

Existing calls still work:

```php
$app->uiFramework('bootstrap');
$app->uiFramework('bulma');
$app->uiFramework('native');
```

`UiTheme::isBootstrap()`, `UiTheme::isBulma()`, and `UiTheme::isNative()` are preserved for compatibility.

See also: [UiTheme](UiTheme), [UiLogBarRenderer](UiLogBarRenderer), [Application](Application), [Form](Form), [FormControl](FormControl), [Pagination](Pagination), [AdapterRegistry](AdapterRegistry).
