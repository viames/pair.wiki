# Pair framework: ChartJs

`Pair\Helpers\ChartJs` builds Chart.js configuration and rendering script from PHP.

## Constructor

```php
new ChartJs(string $type, ?string $elementId = null)
```

Supported types include: `line`, `bar`, `radar`, `doughnut`, `pie`, `polarArea`, `bubble`, `scatter`.

## Key methods

* `dataset(ChartJsDataset $dataset): self`
* `labels(array $labels): self`
* `options(array $options): self`
* `animation(...)`, `aspectRatio(...)`
* `horizontal(): self`
* `hideLegend(): self`
* plugin helpers like `datalabels(...)`
* `render(): string`

## Implementation example

```php
use Pair\Helpers\ChartJs;
use Pair\Helpers\ChartJsDataset;

$chart = new ChartJs('line', 'salesChart');
$chart->labels(['Jan', 'Feb', 'Mar']);
$chart->dataset((new ChartJsDataset('Sales'))->data([10, 20, 15]));
$chart->hideLegend();

echo $chart->render();
```

## Notes

* You must include Chart.js library in your page separately.

See also: [ChartJsDataset](Home), [View](View), [TemplateRenderer](TemplateRenderer).
