# Pair framework: PluginInterface

`Pair\Core\PluginInterface` is the minimal runtime contract for Pair v4 extension packages.

It is separate from the legacy package installer classes `Pair\Helpers\Plugin` and `Pair\Helpers\PluginBase`.

## Contract

```php
namespace Pair\Core;

interface PluginInterface {
    public function register(Application $app): void;
}
```

## Manual registration

Plugins are registered explicitly from application bootstrap:

```php
use Pair\Core\Application;

$app = Application::getInstance();
$app->registerPlugin(new StripePlugin());
```

There is no automatic discovery, no mandatory manifest, and no dependency injection container.

## Example plugin

```php
use Pair\Core\AdapterKeys;
use Pair\Core\Application;
use Pair\Core\PluginInterface;

final class StripePlugin implements PluginInterface {

    public function register(Application $app): void {
        $app->setAdapter(AdapterKeys::PAYMENTS, new StripeGateway());
    }

}
```

Plugins may register adapters, routes, UI renderers, or runtime configuration. Required behavior must live in code and configuration, not in comments or docblocks.

See also: [Application](Application), [AdapterRegistry](AdapterRegistry), [Plugin](Plugin), [PluginBase](PluginBase), [UiRenderer](UiRenderer).
