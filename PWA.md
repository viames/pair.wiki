# Pair framework: PWA helpers

Pair includes frontend files for Progressive Web App behavior without build tools.

Default asset location in installed projects:

* `public/assets/PairPWA.js`
* `public/assets/PairSW.js`
* `public/assets/PairRouter.js`
* `public/assets/PairSkeleton.js`
* `public/assets/PairDevice.js`
* `public/assets/PairPush.js`
* `public/assets/PairPasskey.js`
* `public/assets/PairUI.js`

## What each file does

* `PairPWA.js`: service worker registration and lifecycle helpers, offline/online events, background sync helpers.
* `PairSW.js`: default service worker with precache/runtime cache strategy and offline fallback.
* `PairRouter.js`: progressive navigation for server-rendered pages (History API).
* `PairSkeleton.js`: loading skeleton toggles via `data-skeleton`.
* `PairDevice.js`: wrappers around browser device APIs (permissions/geolocation/etc.).
* `PairPush.js`: push subscription lifecycle helper.
* `PairPasskey.js`: Passkey/WebAuthn helper for login/registration/credential management.

## Frontend quick start

```html
<script src="/assets/PairUI.js" defer></script>
<script src="/assets/PairPWA.js" defer></script>
<script src="/assets/PairRouter.js" defer></script>
<script src="/assets/PairSkeleton.js" defer></script>
<script src="/assets/PairDevice.js" defer></script>
<script src="/assets/PairPush.js" defer></script>
<script src="/assets/PairPasskey.js" defer></script>
```

```html
<script>
document.addEventListener('DOMContentLoaded', async () => {
  await PairPWA.init({
    swUrl: '/assets/PairSW.js',
    scope: '/',
    swOfflineFallback: '/offline.html',
    reloadOnControllerChange: true
  });

  PairRouter.start({
    viewSelector: '[data-pair-router-view]'
  });

  PairSkeleton.autoBind({ withStyles: true });
});
</script>
```

## Backend helpers for manifest and service worker config

Pair provides:

* `Pair\Helpers\PwaManifest`
* `Pair\Helpers\PwaConfig`

Example:

```php
use Pair\Helpers\PwaConfig;
use Pair\Helpers\PwaManifest;

PwaManifest::write(APPLICATION_PATH . '/public/manifest.webmanifest', [
    'name' => 'My Pair App',
    'short_name' => 'PairApp',
    'start_url' => '/',
    'scope' => '/',
    'theme_color' => '#1b6ec2',
    'background_color' => '#ffffff',
]);

$swUrl = PwaConfig::buildServiceWorkerUrl('/assets/PairSW.js', [
    'offlineFallback' => '/offline.html',
    'cache' => [
        'pageStrategy' => 'network-first',
        'apiStrategy' => 'network-first',
        'assetStrategy' => 'stale-while-revalidate',
        'maxRuntimeEntries' => 400
    ],
    'sync' => [
        'maxQueueEntries' => 300,
        'maxAttempts' => 6
    ]
]);
```

Use the generated URL when registering the service worker if you want runtime policy from backend config.

## Offline queued writes

Use `PairPWA.fetchWithQueue(...)` for POST/PUT/PATCH/DELETE calls that should be retried while offline:

```js
await PairPWA.fetchWithQueue('/api/orders/save', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'X-Pair-Background-Sync': '1'
  },
  body: JSON.stringify({ orderId: 123 })
});
```

## Important notes

* Service workers require HTTPS (except localhost).
* Keep pages usable even without JS (progressive enhancement).
* Keep manifest linked in `<head>`.
* Use one service worker URL consistently when combining `PairPWA`, `PairPush`, and `PairPasskey`.

## Related pages

* [PairUI.js](PairUI.js)
* [PairPush.js](PairPush.js)
* [PairPasskey.js](PairPasskey.js)
* [PasskeyController](PasskeyController)
* [PasskeyAuth](PasskeyAuth)
* [UserPasskey](UserPasskey)
* [PwaConfig](PwaConfig)
* [PwaManifest](PwaManifest)
* [PushDispatcher](PushDispatcher)
* [SubscriptionRepository](SubscriptionRepository)
* [WebPushSender](WebPushSender)
* [VapidConfig](VapidConfig)
* [Notification](Notification)
* [DeliveryResult](DeliveryResult)
* [API](API)
* [Application](Application)
