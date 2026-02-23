# Pair framework: Address

`Pair\Html\FormControls\Address` renders an address-oriented form control.

## Main methods

* `render(): string`

## Implementation example

```php
$address = new \Pair\Html\FormControls\Address('shippingAddress', [
    'label' => 'Shipping address',
    'required' => true,
]);

echo $address->render();
```

See also: [FormControl](FormControl), [Textarea](Textarea).
