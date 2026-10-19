# Pair framework: Country

`Pair\Models\Country` represents country metadata used by locale and language features.

## Main behavior

* `_init()` configures fields and constraints.

## Implementation example

```php
use Pair\Models\Country;

$it = Country::firstWhere('code', 'IT');
if ($it) {
	echo htmlspecialchars($it->englishName, ENT_QUOTES, 'UTF-8');
}
```

## Notes

* Used by language and localization layers.

See also: [Language](Language), [Locale](Locale).
