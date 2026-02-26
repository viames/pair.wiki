# Pair framework: Textarea

`Pair\Html\FormControls\Textarea` renders multi-line text fields.

## Methods

* `rows(int $rowsNumber): self`
* `cols(int $columnsNumber): self`
* `value(string|int|float|DateTime|null $value): static`
* `render(): string`

## Behavior

* `value(...)` is mapped to caption/content (text between opening and closing `<textarea>` tags).
* `rows()` and `cols()` are optional; omitted values are not rendered.
* Other attributes (`required`, `placeholder`, classes, etc.) are inherited from [FormControl](FormControl).

## Examples

```php
$description = (new \Pair\Html\FormControls\Textarea('description'))
    ->rows(6)
    ->cols(80)
    ->placeholder('Describe the issue')
    ->required()
    ->value('Initial content');

echo $description->render();
```

Read-only notes area:

```php
$notes = (new \Pair\Html\FormControls\Textarea('notes'))
    ->rows(4)
    ->readonly()
    ->value($auditTrailText);
```

## Validation

Uses base `FormControl::validate()`.

See also: [Text](Text), [FormControl](FormControl), [Form](Form).
