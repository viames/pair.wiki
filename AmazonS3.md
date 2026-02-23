# Pair framework: AmazonS3

`Pair\Services\AmazonS3` provides S3 storage operations through AWS SDK.

## Constructor

```php
new AmazonS3(string $key, string $secret, string $region, string $bucket)
```

## Main methods

* `bucket(): string`
* `put(string $filePath, string $destination): void`
* `get(string $remoteFile, string $localFilePath): bool`
* `read(string $remoteFile): string`
* `exists(string $remoteFile): bool`
* `delete(string $remoteFile): bool`
* `deleteDir(string $remoteDir): bool`
* `presignedUrl(string $remoteFile, int $expiration = 3600): ?string`
* `validUrl(string $url, int $skew = 30): bool`
* `rawClient(): S3Client`

## Implementation example

```php
use Pair\Services\AmazonS3;

$s3 = new AmazonS3($key, $secret, 'eu-west-1', 'my-bucket');
$s3->put('/tmp/report.pdf', 'reports/2026/report.pdf');

$url = $s3->presignedUrl('reports/2026/report.pdf', 900);
```

See also: [Upload](Upload), [AmazonSes](AmazonSes).
