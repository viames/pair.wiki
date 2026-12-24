# Pair framework: UploadedFile

`Pair\Http\UploadedFile` represents one HTTP uploaded file.

It replaces the legacy `Pair\Helpers\Upload` helper in Pair v4 and keeps upload handling in the HTTP layer.

## Factories

### `fromGlobals(string $fieldName): UploadedFile`

Builds an object from `$_FILES[$fieldName]`.

### `fromArray(array $file, ?string $fieldName = null): UploadedFile`

Builds an object from one normalized `$_FILES` entry.

### `fromLocalFile(string $path, ?string $clientFilename = null, ?string $clientMediaType = null, ?string $fieldName = null): UploadedFile`

Builds an object around a trusted local file for tests, CLI flows, or internal imports.

## Metadata

* `fieldName(): ?string`
* `clientFilename(): string`
* `safeClientFilename(): string`
* `temporaryPath(): string`
* `size(): int`
* `error(): int`
* `isOk(): bool`
* `errorMessage(): ?string`
* `clientMediaType(): ?string`
* `detectedMediaType(): ?string`
* `mediaType(): ?string`
* `mediaCategory(): ?string`
* `extension(): ?string`
* `checksum(string $algorithm = 'md5'): string`

`mediaType()` prefers the file contents detected by PHP 8 Fileinfo, then tries `mime_content_type()` when available. It falls back to the client value only when server detection yields no type.

## Storage

### `moveTo(string $directory, ?string $filename = null, bool $overwrite = false): string`

Moves the upload to a local directory and returns the final path.

Behavior:

* validates the PHP upload error before moving
* uses `move_uploaded_file()` for real HTTP uploads
* sanitizes the destination filename
* creates missing destination folders with `0775`
* stores files with `0664`
* avoids overwriting by appending a numeric suffix unless `$overwrite` is `true`

### `putToStorage(string $objectKey, FileStorageInterface $storage): void`

Validates the upload, trims the destination and rejects an empty key. The adapter receives the temporary path and key through `put()`. It must leave the local source intact and throw on failure. Select the destination on the server.

```php
use Pair\Contracts\FileStorageInterface;
use Pair\Core\AdapterKeys;

$storage = $app->adapters()->require(AdapterKeys::STORAGE, FileStorageInterface::class);
$upload->putToStorage('avatars/user-42.png', $storage);
```

### `putToS3(string $objectKey, AmazonS3 $amazonS3): void`

Uploads the temporary file directly to S3 through `Pair\Services\AmazonS3`.

## Examples

Local storage:

```php
use Pair\Http\UploadedFile;

$upload = UploadedFile::fromGlobals('avatar');
$path = $upload->moveTo(APPLICATION_PATH . '/public/uploads');
```

Custom filename:

```php
$path = $upload->moveTo(
    APPLICATION_PATH . '/public/uploads',
    'user-42-avatar.png'
);
```

S3 storage:

```php
$upload->putToS3('avatars/user-42.png', $amazonS3);
```

Validation example:

```php
if ('image' !== $upload->mediaCategory()) {
    throw new \RuntimeException('Avatar must be an image.');
}
```

Upload error handling:

```php
$upload = UploadedFile::fromGlobals('avatar');

if (!$upload->isOk()) {
    throw new \RuntimeException($upload->errorMessage() ?? 'Upload failed.');
}

$checksum = $upload->checksum('sha256');
```

See also: [FileMediaType](FileMediaType), [AmazonS3](AmazonS3), [File](File), [Form](Form).
