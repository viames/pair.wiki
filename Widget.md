# Pair framework: Widget

`Pair\Html\Widget` renders reusable PHP widget snippets from the application widget folder.

Default widget folder:

* `APPLICATION_PATH/widgets/`

Each widget is a `.php` file (for example `widgets/stats.php`).

## Usage

```php
use Pair\Html\Widget;

$widget = new Widget('stats');
$html = $widget->render();
```

## Main methods

### `__construct(string $name)`

Sets widget name (file without extension).

### `render(): string`

Loads `APPLICATION_PATH/widgets/<name>.php` and returns rendered HTML.

If file is missing, throws `PairException` with `ErrorCodes::WIDGET_NOT_FOUND`.

### `availableWidgets(): array`

Returns list of available widget names by scanning widget folder.

```php
$list = Widget::availableWidgets();
```

## Notes

* Widget rendering is output-buffer based (`ob_start` + `require`).
* Widget file has access to currently available PHP scope at render time.

See also: [View](View), [Application](Application), [Classes-folder](Classes-folder).
