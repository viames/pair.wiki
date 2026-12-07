# Pair framework: Template

`Pair\Models\Template` manages installed application templates/themes as package records.

## Main methods

* `getDefault(): ?Template`
* `getByName(string $name): ?Template`
* `getPath(): string`
* `getPackageBaseFolder(): string`
* `getStyleFile(string $styleName): string`
* `getInstallablePackage(): InstallablePackage`
* `packageRecordExists(string $name): bool`
* `storeFromPackageManifest(SimpleXMLElement $options): bool`

Lifecycle hook:

* `beforeDelete()` removes the template package folder.

## Implementation example

```php
$template = \Pair\Models\Template::getDefault();
if ($template !== null) {
    \Pair\Html\TemplateRenderer::parse($template->getStyleFile('default'));
}
```

See also: [TemplateRenderer](TemplateRenderer), [InstallablePackage](InstallablePackage), [Application](Application).
