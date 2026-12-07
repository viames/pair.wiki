# Pair framework: Audit

`Pair\Models\Audit` stores audit trail events for security-sensitive operations.

## Main behavior

Lifecycle hooks:

* `_init()` binds the model's date, integer and JSON columns.
* `beforeCreate()` fills in the current user when no user ID was provided.

The built-in helpers check the [audit flags](Configuration-file#audit-events)
before writing. Use `getAuditList()` to inspect the available event names and
individual flag values.

## Implementation example

```php
$audit = new \Pair\Models\Audit();
$audit->event = 'shipment_created';
$audit->createdAt = new \DateTime();
$audit->details = (object) ['shipmentId' => 42];
$audit->store();
```

## Notes

* Frequently written by model hooks (for example ACL/group changes).

See also: [Acl](Acl), [Group](Group), [ErrorLog](ErrorLog).
