# Pair framework: Translator

`Pair\Helpers\Translator` is Pair’s localization singleton.

It loads language strings, resolves current locale, and returns translated text.

## Main methods

### Singleton and locale

* `getInstance(): Translator`
* `getCurrentLocale(): Locale`
* `getDefaultLocale(): Locale`
* `setLocale(Locale $newLocale): void`
* `resetLocale(): void`
* `getCurrentLanguageCode(): ?string`

### Module scope

* `setModuleName($moduleName): void`

Used by controllers to scope module-specific translation files.

### Translation lookup

* `do(string $key, string|array|null $vars = null, bool $warning = true, string|Callable|null $default = null): string`

Implementation example:

```php
use Pair\Helpers\Translator;

$title = Translator::do('WELCOME_TITLE');
$message = Translator::do('WELCOME_USER', ['name' => 'John']);
$fallback = Translator::do('MISSING_KEY', null, false, 'Default text');
```

### Utilities

* `stringExists($key): bool`
* `translateSelectOptions(array $optSelect): array`
* `translateActiveRecordList(array|Collection $list, string $propertyName): array|Collection`

## Notes

* In missing-key cases, Translator can log warnings and fallback to default locale strings.
* Locale is also applied to PHP via `setlocale(...)`.

See also: [Controller](Controller), [AppException](AppException), [Configuration-file](Configuration-file).
