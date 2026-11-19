## Upgrade to Pair v4

### Goal

Pair v4 moves application code away from implicit `ActiveRecord` payloads and hidden MVC state toward:

- explicit read models
- immutable request input
- explicit page and JSON responses

The API documentation path follows the same rule: CRUD OpenAPI response schemas now derive from `readModel` when configured.
Legacy `Pair\Core\Controller` and `Pair\Core\View` remain available only as migration bridges and emit deprecation notices outside production.

### Pair 4.1.15: Smaller ACL reads

Group authorization reads only the module and action. A newly loaded user reads
its group's current ACL. See the [release upgrade and rollback notes](https://github.com/viames/pair/blob/4.1.15/UPGRADE_V4.md#pair-4115-smaller-acl-reads).

### Pair 4.1.12: MySQL 26.10 and utf8mb4

Pair 4.1.12 adds MySQL 26.10 integration coverage alongside MySQL 8.0/8.4
and makes `utf8mb4` the connection default. Public database method signatures are unchanged.
See the canonical [framework upgrade notes](https://github.com/viames/pair/blob/main/UPGRADE_V4.md#pair-4112-mysql-2610-and-utf8mb4)
for application rollout, Composer path repositories and rollback, and
[Database](Database#mysql-compatibility-and-unicode) for charset and server-upgrade behavior.

### Upgrade Tool

Run the upgrader from the application root:

```sh
php vendor/viames/pair/scripts/upgrade-to-v4.php --dry-run
php vendor/viames/pair/scripts/upgrade-to-v4.php --write
```

Inside this repository you can also run:

```sh
composer run upgrade-to-v4 -- --dry-run
composer run upgrade-to-v4 -- --write
```

The upgrader skips `.git`, `node_modules`, `vendor`, and `tests` folders so it updates application runtime code and package metadata without rewriting external code or test assertions.

### What the Upgrader Rewrites Automatically

- controller imports from `Pair\Core\Controller` to `Pair\Web\Controller`, including aliased imports, only when the controller already returns an explicit `PageResponse`, `JsonResponse`, or `ResponseInterface`
- legacy `_init()` hooks to `boot()` in controllers already migrated to the new response-oriented base
- legacy controller `lang()` calls to an explicit `translate()` helper when the controller is already safe to switch to `Pair\Web\Controller`
- `ApiExposable::apiConfig()` blocks that still lack both `readModel` and `resource`
- common `ApiResponse::respond($object->toArray())` and `Utilities::jsonResponse($object->toArray())` patterns by wrapping them through `Pair\Data\Payload`
- readonly `*PageState` skeleton classes inside `modules/*/classes/` for legacy `View` files that assign layout variables through `assign()`, including the imports required by the generated code
- dedicated warnings for legacy `View::assignState()` usage so existing typed state wiring is moved into the controller without generating redundant skeletons
- old Runtime Plugin API references to Runtime Extension names, including `PluginInterface`, `RuntimePluginInterface`, `registerPlugin()`, and `registerRuntimePlugin()`
- old installable plugin API references to Installable Package names, including `Plugin`, `PluginBase`, `InstallablePlugin`, `installPackage()`, `downloadPackage()`, `createManifestFile()`, `getManifestByFile()`, `getPlugin()`, `pluginExists()`, and `storeByPlugin()`
- installable package manifests from `<plugin>` nodes to `<package>` nodes
- package-related Composer keywords and known package translation keys

### What the Upgrader Reports but Does Not Rewrite Blindly

- controllers that still depend on implicit MVC state such as `setView()`, `$this->model`, `$this->view`, `loadModel()`, `loadModelForActions()`, `raiseError()`, or `getObjectRequestedById()`
- legacy `View` classes
- legacy views that still own controller-side responsibilities such as `pageTitle()`, `Breadcrumb::path()`, or active-menu mutations
- legacy views that still load data from `$this->model`
- `setView()` and `assign()` / `assignState()` calls
- `ActiveRecord::html()` usage
- `reload()` flows
- Runtime Extension classes whose class name still ends with `Plugin`; rename the class and file manually when autoloading permits it
- legacy `Pair\Helpers\Upload` usage; migrate manually to `Pair\Http\UploadedFile`

These cases need manual migration because they depend on application-specific state and layout intent.
The upgrader is conservative on purpose: it rewrites only low-risk patterns and reports the rest explicitly.

The framework now also emits deprecation notices in non-production environments when a module still extends `Pair\Core\Controller` or `Pair\Core\View`, so the remaining runtime legacy path stays visible during the migration.

Pair v4 native PHP sessions now use an app-scoped cookie name derived from `APP_NAME` and a cookie path derived from the current `URL_PATH`, instead of the shared `PHPSESSID` default. This avoids local multi-application collisions on the same host. Existing browser sessions created with `PHPSESSID` are not reused after the upgrade, so users may need to log in once.

Pair v4 remember-me tokens are now device-scoped. Creating or renewing a remember-me cookie no longer deletes the user's other remember-me records, and logout removes only the token represented by the current browser cookie. Applications that previously relied on login from one browser to revoke remembered access from all other browsers should add an explicit account-level revocation flow.

Pair v4 also ships reusable native mobile stacks for apps that use Pair APIs. `mobile/ios/PairMobileKit` and `mobile/android/PairMobileAndroid` standardize cookie-free transport, Bearer auth with `remember_me=true`, short-lived access tokens, optional persistent refresh tokens, migratable local storage, verified startup bootstrap, single-flight refresh, and remote image caching. The PHP API layer includes default mobile auth endpoints under `Pair\Api\ApiController::authAction()`, backed by `api_tokens` and [`ApiToken`](ApiToken); apply the Pair auth migrations, including `migrations/20260510_api_tokens.sql` and `migrations/20260510_api_tokens_device_metadata.sql`, and review `PAIR_MOBILE_ACCESS_TOKEN_LIFETIME` / `PAIR_MOBILE_REFRESH_TOKEN_LIFETIME` before enabling native apps. Use `Pair\Api\OpenApi\SpecGenerator::addMobileAuthPaths()` to publish the mobile auth contract in OpenAPI. See [Mobile auth app setup](Mobile-auth-app-setup), [Mobile iOS stack](Mobile-iOS-stack), and [Mobile Android stack](Mobile-Android-stack) before wiring a native app directly to custom auth code.

### Documentation Style

Code examples in Pair v4 documentation should prefer imported class names over fully qualified type paths.

Use this style:

```php
use Pair\Web\PageResponse;

/**
 * Render the default page.
 */
public function defaultAction(): PageResponse {
	// ...
}
```

Avoid this style:

```php
/**
 * Render the default page.
 */
public function defaultAction(): \Pair\Web\PageResponse {
	// ...
}
```

Fully qualified names should only be used when they improve clarity or when the surrounding code intentionally has no import section.

### Target Pair v4 Shape

#### Web controller

```php
use Pair\Web\Controller;
use Pair\Web\PageResponse;

final class UserController extends Controller {

	/**
	 * Prepare explicit controller dependencies.
	 */
	protected function boot(): void {}

	/**
	 * Render the default user page.
	 */
	public function defaultAction(): PageResponse {

		$user = new User(7);
		$state = UserPageState::fromRecord($user);

		return $this->page('default', $state, 'User');

	}

}
```

#### Read model

```php
use Pair\Data\ArraySerializableData;
use Pair\Data\MapsFromRecord;
use Pair\Data\ReadModel;
use Pair\Orm\ActiveRecord;

final readonly class UserPageState implements ReadModel, MapsFromRecord {

	use ArraySerializableData;

	/**
	 * Create the read model from explicit public fields.
	 */
	public function __construct(
		public int $id,
		public string $name
	) {}

	/**
	 * Map an ORM record to the public read model.
	 */
	public static function fromRecord(ActiveRecord $record): static {

		return new self(
			(int)$record->id,
			(string)$record->name
		);

	}

	/**
	 * Export the read model for JSON responses.
	 */
	public function toArray(): array {

		return [
			'id' => $this->id,
			'name' => $this->name,
		];

	}

}
```

#### API config

```php
use Pair\Api\ApiExposable;
use Pair\Orm\ActiveRecord;

final class User extends ActiveRecord {

	use ApiExposable;

	/**
	 * Return the explicit CRUD API contract.
	 */
	public static function apiConfig(): array {

		return [
			'readModel' => UserReadModel::class,
			'includes' => ['group'],
			'includeReadModels' => ['group' => GroupReadModel::class],
		];

	}

}
```

### Recommended Manual Migration Order

1. run the upgrader in `--dry-run`
2. fix every warning related to legacy controllers, `View`, `setView()`, `assign()`, `html()`, and `reload()`
3. replace `Pair\Data\Payload` bridges with app-specific readonly read models
4. refine the generated `*PageState` skeleton classes by replacing `mixed` with concrete application types
5. update layouts to read from the typed `$state` object
6. update API resources from legacy `resource` adapters to `readModel` classes
7. replace `Pair\Helpers\Upload` with `Pair\Http\UploadedFile::fromGlobals($fieldName)`, then use `moveTo(...)` for local storage or `putToS3(...)` for S3 storage

### Validation

After the migration:

- run the application test suite
- hit one HTML route using the new `PageResponse` path
- hit one JSON route using the new `readModel` path
- run `scripts/benchmark-v4.php` to compare common-path costs

See also: [Pair-v4-Design](Pair-v4-Design), [Controller](Controller), [Input](Input), [UploadedFile](UploadedFile), [ReadModel](ReadModel), [Payload](Payload), [PageResponse](PageResponse), [JsonResponse](JsonResponse), [Generator](Generator), [Mobile iOS stack](Mobile-iOS-stack), [Mobile Android stack](Mobile-Android-stack).

### Shared password hashes with Pair 1

Pair 4.1.2 adds two optional `.env` settings. When omitted, the previous behavior is unchanged:

| Setting | Default | Behavior |
| --- | --- | --- |
| `PAIR_PASSWORD_HASH_ALGORITHM` | `auto` | Argon2id when supported by PHP, otherwise bcrypt. `bcrypt` forces bcrypt at cost 12; `argon2id` requires runtime support. Invalid values raise an exception. |
| `PAIR_PASSWORD_REHASH_ON_LOGIN` | `true` | Successful web and token logins upgrade verified hashes to the selected policy when needed. `false` preserves the stored hash without writing it. |

Before allowing Pair 4 to authenticate against a users table still shared with Pair 1, configure both:

```dotenv
PAIR_PASSWORD_HASH_ALGORITHM=bcrypt
PAIR_PASSWORD_REHASH_ON_LOGIN=false
```

These settings preserve existing hashes at login and produce bcrypt hashes for new users and password changes/resets through `User::getHashedPasswordWithSalt()`. Password verification remains unchanged. Applications generating hashes independently must follow the same compatible policy.

Disabling rehash alone does not make newly generated Argon2id hashes compatible with Pair 1. Existing Argon2id hashes cannot be converted directly: the original password or a password reset is required. No schema migration or bulk password rewrite is needed. Before deployment, verify that a test account can log in to both applications and that Pair 4 login leaves its stored hash identical.
