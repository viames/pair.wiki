## Upgrade to Pair v4

### Goal

Pair v4 uses explicit page and API responses, immutable request input and
read models. Existing legacy controllers and views have a migration path.
Follow the [framework upgrade guide](https://github.com/viames/pair/blob/main/UPGRADE_V4.md) from the application's current
major version.

### Release-specific changes

* [ORM fixes, adapter contracts and quality checks in 4.5.0](https://github.com/viames/pair/blob/4.5.0/UPGRADE_V4.md#pair-450-orm-adapter-contracts-and-framework-quality)
* [Shared CSS text wrapping in 4.4.11](https://github.com/viames/pair/blob/4.4.11/UPGRADE_V4.md#pair-4411-text-wrapping-in-shared-css)
* [Motion and navigation assets in 4.4.8](https://github.com/viames/pair/blob/main/UPGRADE_V4.md#pair-448-motion-and-navigation-assets)
* [Scoped loading skeletons in 4.4.7](https://github.com/viames/pair/blob/main/UPGRADE_V4.md#pair-447-scoped-loading-skeletons)
* [PairMotion from 4.2.0](https://github.com/viames/pair/blob/main/UPGRADE_V4.md#pair-420-pairmotion)
* [Microsoft Edge Web Push in 4.1.16](https://github.com/viames/pair/blob/main/UPGRADE_V4.md#pair-4116-microsoft-edge-web-push)
* [Unknown actions in 4.1.14](https://github.com/viames/pair/blob/main/UPGRADE_V4.md#pair-4114-unknown-controller-actions)
* [Composer CLI and starter compatibility in 4.1.12](https://github.com/viames/pair/blob/main/UPGRADE_V4.md#pair-4112-composer-cli-and-stable-starter)

### Pair 4.1.15: Smaller ACL reads

A newly loaded user reads its group's current ACL. See the [release notes](https://github.com/viames/pair/blob/main/UPGRADE_V4.md#pair-4115-smaller-acl-reads).

### Pair 4.1.12: MySQL 26.10 and utf8mb4

Pair configures the MySQL connection for `utf8mb4`. Check [database and schema compatibility](Database#mysql-compatibility-and-unicode) and the [upgrade and rollback steps](https://github.com/viames/pair/blob/main/UPGRADE_V4.md#pair-4112-mysql-2610-and-utf8mb4).

### Upgrade Tool

From the application root, preview the v4 changes with:

```sh
php vendor/viames/pair/scripts/upgrade-to-v4.php --dry-run
```

See the [required sequence and write modes](https://github.com/viames/pair/blob/main/UPGRADE_V4.md#upgrade-tool) before applying
changes, especially when starting from Pair 1 or 2.

### What the Upgrader Rewrites Automatically

The upgrader handles known, low-risk code patterns. Review the
[automatic rewrites](https://github.com/viames/pair/blob/main/UPGRADE_V4.md#what-the-upgrader-rewrites-automatically) and inspect
your working-tree diff after write mode.

### What the Upgrader Reports but Does Not Rewrite Blindly

Plan manual changes for view state, application-owned controller behavior,
legacy uploads and other [reported patterns](https://github.com/viames/pair/blob/main/UPGRADE_V4.md#what-the-upgrader-reports-but-does-not-rewrite-blindly).

### Documentation Style

Follow the [example conventions](https://github.com/viames/pair/blob/main/UPGRADE_V4.md#documentation-style) when documenting migrated modules.

### Target Pair v4 Shape

#### Web controller

Return a [PageResponse](PageResponse) with typed state from a [web controller](Controller).
See the [complete controller example](https://github.com/viames/pair/blob/main/UPGRADE_V4.md#web-controller).

#### Read model

Define exported fields in a [ReadModel](ReadModel). See the [record mapping example](https://github.com/viames/pair/blob/main/UPGRADE_V4.md#read-model).

#### API config

Set the resource's `readModel` in [CrudResourceConfig](CrudResourceConfig).
See the [API configuration example](https://github.com/viames/pair/blob/main/UPGRADE_V4.md#api-config).

### Recommended Manual Migration Order

Use the [migration order](https://github.com/viames/pair/blob/main/UPGRADE_V4.md#recommended-manual-migration-order) to phase
controller, layout, API and [upload](UploadedFile) changes.

### Validation

Run application tests and verify a migrated page and API response.
See the [validation steps](https://github.com/viames/pair/blob/main/UPGRADE_V4.md#validation). To add native clients after the
upgrade, follow [Mobile auth app setup](Mobile-auth-app-setup).

### Shared password hashes with Pair 1

Use the [password compatibility settings and rollout checks](https://github.com/viames/pair/blob/main/UPGRADE_V4.md#shared-password-hashes-with-pair-1)
before enabling Pair 4 login against a users table that Pair 1 still uses.
