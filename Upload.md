# Pair framework: Upload

`Pair\Helpers\Upload` manages uploaded files from form fields.

It validates upload status and provides local or S3 save helpers.

## Constructor

### `__construct(string $fieldName)`

Initializes upload object from `$_FILES[$fieldName]`.

## Main methods

### `save(string $path, ?string $name = null, bool $random = false): bool`

Saves file locally.

### `saveS3(string $filePath, AmazonS3 $amazonS3): void`

Uploads file using provided `AmazonS3` service.

### `getLastError(): ?string`

Returns last upload-related error.

## Implementation example

```php
use Pair\Helpers\Upload;

$upload = new Upload('avatar');

if (!$upload->save(APPLICATION_PATH . '/public/uploads', null, true)) {
    throw new \Exception($upload->getLastError() ?? 'Upload failed');
}
```

S3 example:

```php
$upload->saveS3('avatars/user-42.jpg', $amazonS3);
```

See also: [AmazonS3](AmazonS3), [Utilities](Utilities), [Form](Form).
