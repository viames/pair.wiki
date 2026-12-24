# Pair framework: Report

`Pair\Services\Report` is an abstract base for spreadsheet exports (PhpSpreadsheet).

XLSX generation requires the optional `phpoffice/phpspreadsheet` package, which is not installed by Pair itself:

```sh
composer require phpoffice/phpspreadsheet
```

When PhpSpreadsheet is unavailable, `getSpreadsheet()` and the native XLSX writer raise a `PairException` with `MISSING_CONFIGURATION`. Guest exports retain the spreadsheet locale if there is no default Pair locale.

Saving a `.csv` file uses Pair's CSV writer directly. The `CSV` builder can optionally use the external `csv2xlsx` executable for XLSX conversion, with PhpSpreadsheet as the fallback when the executable is unavailable.

## Main methods

* `save(string $filePath): bool`
* `download(): void`
* `setTitle(string $title): self`, `setSubject(string $subject): self`
* `setBuilder(string $library): self`
* `getSpreadsheet(): Spreadsheet`

Protected helpers for subclasses:

* `addColumn(string $head, ?string $format = null): self`
* `addRow(array $indexedCellsValue): void`
* `setDataAndColumnsFromDictionary(array $dictionary): self`
* `setDataAndColumnsFromObjects(array $objectList): self`

## Implementation example

```php
final class OrdersReport extends \Pair\Services\Report {
	/**
	 * Populate the report columns and rows.
	 */
	public function build(array $rows): void {
		$this->addColumn('Order #')
			->addColumn('Customer')
			->addColumn('Total');

		foreach ($rows as $row) {
			$this->addRow([$row['id'], $row['customer'], $row['total']]);
		}
	}
}

$report = new OrdersReport();
$report->setTitle('Orders')->build($data);
$report->save(APPLICATION_PATH . '/temp/orders.xlsx');
```

## Notes

* Override `beforeSave()` and `afterSave()` for custom hooks.
* Date/boolean format helpers are available in the base class.
* The `Date` and `DateTime` formats accept both mutable and immutable PHP dates. They produce `d/m/Y` and `d/m/Y H:i:s` in CSV and Excel. The exact keyword `Date` takes precedence over PHP's `date()` when selecting an Excel formatter.

See also: [Query](Query), [Utilities](Utilities).
