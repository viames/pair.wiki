# Pair framework: QueryFilter

`Pair\Api\QueryFilter` applies REST-style filtering/sorting/pagination to ActiveRecord list endpoints.

It is used by `CrudController` to parse request parameters and transform them into `Pair\Orm\Query` constraints.

## Supported query parameters

* `filter[field]=value`
* `filter[field]=!value`
* `filter[field]=>=N`, `<=N`, `>N`, `<N`
* `filter[field]=v1,v2,v3` (IN)
* `filter[field]=null`, `!null`
* `sort=field,-otherField`
* `search=keyword`
* `fields=field1,field2`
* `include=rel1,rel2`
* `page=N`
* `perPage=N`

## Model config integration

Allowed filters/sorts/search fields come from model API config (`ApiExposable` pattern), for example:

* `filterable`
* `sortable`
* `searchable`
* `includes`
* `perPage`
* `maxPerPage`
* `defaultSort`

## Main methods

### `apply(): array`

Returns:

* `query` (`Pair\Orm\Query`)
* `page`
* `perPage`
* `fields`
* `includes`

### `count(): int`

Builds count query with current filters/search (without sort/pagination) to compute pagination metadata.

## Example query

`GET /api/faqs?filter[status]=published&search=payment&sort=-created&page=2&perPage=20`

Effects:

* where status = published
* full-text-like search on configured searchable fields
* order by created DESC
* page 2, size 20

## Notes

* Disallowed or unknown fields are ignored.
* `perPage` is clamped to configured maximum.
* Sparse fieldsets (`fields`) and includes (`include`) are parsed but actual response shaping depends on `Resource`/transform logic.

See also: [API](API), [Request](Request), [ApiResponse](ApiResponse), [ActiveRecord](ActiveRecord).
