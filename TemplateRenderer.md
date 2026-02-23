# Pair framework: TemplateRenderer

`Pair\Html\TemplateRenderer` renders template style files and resolves `{{placeholder}}` tokens.

## Main method

### `TemplateRenderer::parse(string $styleFile): void`

Behavior:

1. loads template file content
2. resolves widget placeholders via `Widget::availableWidgets()` and `Widget::render()`
3. replaces standard placeholders from `Application`
4. replaces common placeholders (`baseHref`, `styles`, `scripts`)
5. replaces dynamic variables from `$app->getVars()`
6. outputs final HTML

## Built-in placeholders

Mapped from `Application`:

* `{{langCode}}`
* `{{title}}`
* `{{heading}}`
* `{{content}}`
* `{{logBar}}`

Common placeholders:

* `{{baseHref}}`
* `{{styles}}`
* `{{scripts}}`

## Template file example

```html
<!doctype html>
<html lang="{{langCode}}">
<head>
  <base href="{{baseHref}}">
  <title>{{title}}</title>
  {{styles}}
</head>
<body>
  <main>{{content}}</main>
  {{footerWidget}}
  {{scripts}}
</body>
</html>
```

If a widget named `footerWidget` exists in `widgets/footerWidget.php`, Pair injects its rendered output.

## Usage example

```php
use Pair\Html\TemplateRenderer;

TemplateRenderer::parse(APPLICATION_PATH . '/templates/default.php');
```

See also: [Widget](Widget), [Application](Application), [View](View).
