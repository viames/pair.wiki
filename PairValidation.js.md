# Pair framework: PairValidation.js

`/assets/PairValidation.js` is the browser helper for Pair form validation presets.
It mirrors the preset names from [FormValidationPreset](FormValidationPreset), normalizes values in the browser, and sets native custom validity messages for fields marked with `data-pair-validation-preset`.

## Installation

```html
<script src="/assets/PairValidation.js" defer></script>
```

Global object:

```js
window.PairValidation
```

The script boots automatically on `DOMContentLoaded` and scans the document for preset-backed fields.

## Server-generated usage

The usual path is to let [Form](Form) and [FormControl](FormControl) generate the right attributes:

```php
$form = new \Pair\Html\Form();

$form->emailAddress('email')->required();
$form->iban('ibanCode');
$form->italianVatNumber('vatNumber');
```

`FormControl::preset(...)` adds:

* `data-pair-validation-preset`
* `data-pair-validation-message`
* preset defaults such as `minlength`, `maxlength`, `pattern`, `placeholder`, `inputmode`, and `autocomplete` when supported and not already set

With `PairValidation.js` loaded, the field is normalized on input/change and invalid values are reported through `setCustomValidity(...)`.

## Manual HTML usage

You can also annotate plain HTML controls:

```html
<input
  name="ibanCode"
  data-pair-validation-preset="iban"
  data-pair-validation-message="Enter a valid IBAN."
>
```

For dynamically inserted markup, call `bindDocument(...)` on the container:

```js
// Binds preset fields inside a fragment rendered after page load.
PairValidation.bindDocument(fragment);
```

## Presets

Supported canonical presets:

* `bic`
* `e164_phone`
* `ean13`
* `email`
* `hex_color`
* `iban`
* `ip_address`
* `ipv4_address`
* `ipv6_address`
* `mac_address`
* `slug`
* `url`
* `uuid`
* `it.fiscal_code`
* `it.personal_fiscal_code`
* `it.sdi_recipient_code`
* `it.vat_number`

The same aliases accepted by `FormValidationPreset::canonicalName(...)` are accepted client-side, for example `swift`, `email_address`, `partita_iva`, `piva`, `codice_fiscale`, and `sdi`.

## High-level methods

### `PairValidation.bindDocument(root = document)`

Binds every field with `data-pair-validation-preset` inside a document or container.
Use this after injecting server-rendered fragments or modal content.

### `PairValidation.bindPresetField(field, forcedPreset = null)`

Binds one field to the preset from `field.dataset.pairValidationPreset`.
Pass `forcedPreset` when the preset should be controlled by code instead of markup.

### `PairValidation.validatePresetFields(root = document, showState = false)`

Validates every preset field inside `root` and returns `true` only if all fields are valid.
When `showState` is `true`, the script updates the visible invalid state immediately.

```js
const valid = PairValidation.validatePresetFields(form, true);

if (!valid) {
  // Let the existing form flow stop or focus the first invalid field.
  form.reportValidity();
}
```

### `PairValidation.isValid(preset, value, required = false)`

Normalizes and validates a value with a canonical preset or alias.
Empty values are valid unless `required` is `true`.

### `PairValidation.normalize(preset, value)`

Normalizes a value with the selected preset and returns a string.

## Field-specific helpers

The script exports binding helpers:

* `bindBicField(...)`
* `bindE164PhoneField(...)`
* `bindEan13Field(...)`
* `bindEmailAddressField(...)`
* `bindHexColorField(...)`
* `bindIbanField(...)`
* `bindIpAddressField(...)`
* `bindIpv4AddressField(...)`
* `bindIpv6AddressField(...)`
* `bindMacAddressField(...)`
* `bindSlugField(...)`
* `bindUrlField(...)`
* `bindUuidField(...)`
* `bindItalianFiscalCodeField(...)`
* `bindItalianPersonalFiscalCodeField(...)`
* `bindItalianSdiRecipientCodeField(...)`
* `bindItalianVatNumberField(...)`

It also exports matching validators and normalizers such as `isValidIban(...)`, `normalizeIban(...)`, `isValidItalianVatNumber(...)`, and `normalizeItalianVatNumber(...)`.

## Browser behavior

When a field is bound:

* values are normalized on input and change events
* EAN-13 fields can complete twelve-digit UPC-A values with a leading zero on change
* invalid values call `setCustomValidity(...)` with the field message or preset default
* Bootstrap's `is-invalid` class is toggled for invalid state only
* parent forms get a submit listener that refreshes preset validity before native form reporting

The helper does not add a positive valid class. Applications that need a different visual policy can style native validity or handle form-level classes separately.

## Compatibility alias

For older fiscal-identity integrations, the script also exposes `window.EpFiscalIdentity` when that object does not already exist.
It maps the Italian fiscal-code, VAT number, SdI recipient-code, IBAN, and EAN-13 helpers to the newer `PairValidation` implementation.

## Notes

* Client-side checks are UX hints only. Keep `FormControl::preset(...)`, a preset-backed `Form` helper, or equivalent server-side validation.
* Unknown presets are ignored by binding helpers and return `false` from `isValid(...)`.
* `data-pair-validation-message` overrides the default client-side error message.

See also: [FormValidationPreset](FormValidationPreset), [FormControl](FormControl), [Form](Form), [PairUI.js](PairUI.js).
