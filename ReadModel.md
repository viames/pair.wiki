# Pair framework: ReadModel

`Pair\Data\ReadModel` is the explicit read contract introduced by Pair v4.

Use read models when data leaves persistence and becomes a public shape for HTML, JSON APIs, search documents, or generated OpenAPI response schemas.

The normal Pair v4 path is:

`ActiveRecord` -> `ReadModel` -> `PageResponse` or `JsonResponse`

## Contract

```php
use Pair\Data\ReadModel;

/**
 * Public order representation shared by HTML and JSON responses.
 */
final readonly class OrderReadModel implements ReadModel {

	/**
	 * Build the read model from already-normalized values.
	 */
	public function __construct(
		public int $id,
		public string $number,
		public string $status
	) {}

	/**
	 * Export the public response shape.
	 *
	 * @return	array<string, mixed>
	 */
	public function toArray(): array {

		return [
			'id' => $this->id,
			'number' => $this->number,
			'status' => $this->status,
		];

	}

	/**
	 * Reuse the public array representation for json_encode().
	 *
	 * @return	array<string, mixed>
	 */
	public function jsonSerialize(): array {

		return $this->toArray();

	}

}
```

Most application read models should use [`ArraySerializableData`](ArraySerializableData) instead of writing `jsonSerialize()` by hand.

## Mapping from ActiveRecord

Add [`MapsFromRecord`](MapsFromRecord) when the read model can be built from an `ActiveRecord`.

```php
use Pair\Data\ArraySerializableData;
use Pair\Data\MapsFromRecord;
use Pair\Data\ReadModel;
use Pair\Orm\ActiveRecord;

/**
 * Public customer representation derived from the persistence record.
 */
final readonly class CustomerReadModel implements ReadModel, MapsFromRecord {

	use ArraySerializableData;

	/**
	 * Build the read model from scalar values.
	 */
	public function __construct(
		public int $id,
		public string $name,
		public ?string $email
	) {}

	/**
	 * Build the read model from an ActiveRecord instance.
	 */
	public static function fromRecord(ActiveRecord $record): static {

		return new self(
			(int)$record->id,
			trim((string)$record->name),
			$record->email ? (string)$record->email : null
		);

	}

	/**
	 * Export the API and page-state payload.
	 *
	 * @return	array<string, mixed>
	 */
	public function toArray(): array {

		return [
			'id' => $this->id,
			'name' => $this->name,
			'email' => $this->email,
		];

	}

}
```

## Use in CRUD API config

```php
use Pair\Api\ApiExposable;
use Pair\Orm\ActiveRecord;

/**
 * Customer persistence model exposed through the CRUD API.
 */
final class Customer extends ActiveRecord {

	use ApiExposable;

	/**
	 * Return the explicit Pair v4 CRUD response contract.
	 *
	 * @return	array<string, mixed>
	 */
	public static function apiConfig(): array {

		return [
			'readModel' => CustomerReadModel::class,
			'filterable' => ['id', 'email'],
			'sortable' => ['id', 'name'],
		];

	}

}
```

When `readModel` is configured, [`CrudController`](CrudController) maps records through [`RecordMapper`](RecordMapper) and OpenAPI response schemas are generated from the read model.

## Use in JSON responses

```php
use Pair\Http\JsonResponse;

$customer = new Customer(7);

return new JsonResponse(CustomerReadModel::fromRecord($customer));
```

`JsonResponse` normalizes `ReadModel` payloads through `toArray()` before encoding.

## Notes

* Keep persistence-only fields out of `toArray()`.
* Keep HTML escaping in layouts, not in read models.
* Use read models for public contract shape, not database write validation.
* Use [`Payload`](Payload) only as a migration bridge when a typed read model is not ready yet.

See also: [MapsFromRecord](MapsFromRecord), [ArraySerializableData](ArraySerializableData), [RecordMapper](RecordMapper), [Payload](Payload), [CrudController](CrudController), [PageResponse](PageResponse), [JsonResponse](JsonResponse).
