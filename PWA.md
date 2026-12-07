# Pair framework: PWA helpers

Pair includes frontend files for Progressive Web App behavior without build tools.

Default assets:

* `public/assets/PairPWA.js`
* `public/assets/PairSW.js`
* `public/assets/PairRouter.js`
* `public/assets/PairSkeleton.js`
* `public/assets/pair-skeleton.css`
* `public/assets/PairDevice.js`
* `public/assets/PairPush.js`
* `public/assets/PairPasskey.js`
* `public/assets/PairUI.js`

## What each file does

* `PairPWA.js`: service worker lifecycle, install prompt, offline queue, background refresh, preload.
* `PairSW.js`: default service worker runtime.
* `PairRouter.js`: progressive navigation for server-rendered pages.
* `PairSkeleton.js`: loading skeleton orchestration.
* `PairDevice.js`: wrappers around device/browser APIs.
* `PairPush.js`: push subscription lifecycle.
* `PairPasskey.js`: passkey/WebAuthn helper.
* `PairUI.js`: reactive islands and DOM bindings.

## Frontend quick start

Serve the worker over HTTPS or localhost. Keep `PairSW.js` with the Pair
scripts it precaches. Serve `/assets/PairSW.js` with the response header
`Service-Worker-Allowed: /` for the root deployment below. For an app
mounted under `/my-app/`, use that prefix consistently in the worker URL,
scope, response header, fallback and asset URLs. The built-in precache also
requests the origin root, so make sure `/` returns a public response that can
be cached. See [browser scope rules](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Service-Worker-Allowed).

For Apache, enable `mod_headers` and use this inside the public assets
directory or the corresponding server configuration:

```apache
<Files "PairSW.js">
    Header set Service-Worker-Allowed "/"
</Files>
```

Serve a public `/offline.html` for the fallback below. Include only the
public files that the worker should precache. Use `data-pair-router-view` on
the server-rendered container that PairRouter replaces.

```html
<link rel="stylesheet" href="/assets/pair-skeleton.css">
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
    reloadOnControllerChange: true,
    serviceWorkerConfig: {
      precache: ['/assets/pair-skeleton.css'],
      cache: {
        pageStrategy: 'network-first',
        apiStrategy: 'network-first',
        assetStrategy: 'stale-while-revalidate'
      }
    }
  });

  PairRouter.start({ viewSelector: '[data-pair-router-view]' });
});
</script>
```

## Expired sessions during navigation

For GET document navigations, the service worker converts Pair's HTTP 401 response with
`X-Pair-Auth-Expired: 1` and code `AUTH_SESSION_EXPIRED` into a redirect to the
same-origin `loginUrl`. This also handles browsers that recalculate Fetch Metadata
when forwarding a navigation through `fetch(event.request)`. Background requests,
including PairRouter fragments and API calls, retain the original JSON 401 response.
Invalid, external, credential-bearing or self-redirecting login URLs are not followed.

## PairPWA API

### `PairPWA.init(config = {}): Promise<ServiceWorkerRegistration|null>`

Main boot method.

Useful config fields:

* `swUrl` (default `/assets/PairSW.js`)
* `scope` (default `/`)
* `registerServiceWorker` (default `true`)
* `checkOnline` (default `true`)
* `emitEvents` (default `true`)
* `watchInstallPrompt` (default `true`)
* `reloadOnControllerChange` (default `false`)
* `swOfflineFallback` (default `null`)
* `serviceWorkerConfig` (default `null`)
* `backgroundRefresh` (default `null`)

Example with background refresh:

```js
await PairPWA.init({
  swUrl: '/assets/PairSW.js',
  scope: '/',
  backgroundRefresh: {
    url: '/api/notifications/unread',
    intervalMs: 45000,
    onlyWhenVisible: true,
    onSuccess: async (response) => {
      const data = await response.json();
      console.log('Unread:', data.count);
    },
    onError: (error) => console.error(error)
  }
});
```

### `PairPWA.isSupported(): boolean`

```js
if (!PairPWA.isSupported()) {
  console.warn('Service worker not supported');
}
```

### `PairPWA.canInstall(): boolean`

Returns whether install prompt is currently available.

```js
if (PairPWA.canInstall()) {
  document.getElementById('installApp').hidden = false;
}
```

### `PairPWA.promptInstall(): Promise<{ outcome, platform }>`

Shows install prompt if available.

```js
document.getElementById('installApp').addEventListener('click', async () => {
  const result = await PairPWA.promptInstall();
  console.log(result.outcome, result.platform);
});
```

### `PairPWA.fetchWithQueue(url, options = {}, queueOptions = {})`

Tries normal `fetch`. On network failure for write methods, queues request in SW and returns `202` JSON `{ queued: true, offline: true }`.

Sensitive requests are never persisted or replayed, even when background sync is requested explicitly. This includes requests with an `Authorization` header, token-like query parameters, or authentication/session paths such as `auth`, `login`, `logout`, `oauth`, `passkey`, and `session`. `PairPWA.queueRequest()` returns `false` for these requests, and the service worker discards matching entries created by an older version before replay.

```js
const response = await PairPWA.fetchWithQueue('/api/orders/save', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'X-Pair-Background-Sync': '1'
  },
  body: JSON.stringify({ orderId: 123, status: 'confirmed' })
}, {
  tag: 'orders-sync',
  queueOnFail: true
});
```

Handle queued vs immediate responses explicitly:

```js
const response = await PairPWA.fetchWithQueue('/api/orders/save', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ orderId: 123 })
});

if (response.status === 202) {
  const payload = await response.json();
  console.log('Saved in sync queue:', payload.queued, payload.offline);
} else {
  const payload = await response.json();
  console.log('Saved immediately:', payload);
}
```

Disable queuing when required:

```js
await PairPWA.fetchWithQueue('/api/orders/save', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ orderId: 123 })
}, {
  queueOnFail: false
});
```

### `PairPWA.queueRequest({...})`

Queues a request explicitly.

```js
await PairPWA.queueRequest({
  url: '/api/audit/log',
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: { action: 'PROFILE_UPDATED' },
  tag: 'audit-sync'
});
```

### `PairPWA.flushSyncQueue(tag = 'pair-sync-default')`

Requests SW to flush queued items for a tag.

```js
await PairPWA.flushSyncQueue('orders-sync');
```

### `PairPWA.preload(urls = [])`

Preloads routes/resources via service worker messaging.

```js
await PairPWA.preload(['/orders', '/customers', '/dashboard']);
```

### `PairPWA.registerServiceWorker(swUrl, scope)`

```js
await PairPWA.registerServiceWorker('/assets/PairSW.js', '/');
```

### `PairPWA.startBackgroundRefresh(config)` and `PairPWA.stopBackgroundRefresh()`

```js
const stopRefresh = PairPWA.startBackgroundRefresh({
  url: '/api/heartbeat',
  intervalMs: 30000,
  onlyWhenVisible: false
});

// later
stopRefresh();
PairPWA.stopBackgroundRefresh();
```

### `PairPWA.skipWaiting()` and `PairPWA.updateServiceWorker()`

```js
await PairPWA.updateServiceWorker();
await PairPWA.skipWaiting();
```

## PairPWA browser events

`PairPWA` emits custom events on `window`:

* `pair:pwa:ready`
* `pair:pwa:online`
* `pair:pwa:offline`
* `pair:pwa:install-available`
* `pair:pwa:install-prompt-result`
* `pair:pwa:installed`
* `pair:pwa:sw-registered`
* `pair:pwa:update-ready`
* `pair:pwa:controller-changed`
* `pair:pwa:sw-message`
* `pair:pwa:sync-queued`
* `pair:pwa:background-refresh-start`
* `pair:pwa:background-refresh-success`
* `pair:pwa:background-refresh-error`

Example listener:

```js
window.addEventListener('pair:pwa:sync-queued', (event) => {
  console.log('Queued offline request:', event.detail);
});
```

Update-ready flow example:

```js
window.addEventListener('pair:pwa:update-ready', async (event) => {
  const hasWaiting = !!(event.detail && event.detail.hasWaiting);
  if (!hasWaiting) return;

  // show your "new version available" UI and, on confirm:
  await PairPWA.skipWaiting();
});

window.addEventListener('pair:pwa:controller-changed', () => {
  location.reload();
});
```

## PairRouter methods

### `PairRouter.start(config = {})`

Config keys:

* `viewSelector`
* `linkSelector`
* `activeClass`
* `preloadOnHover`
* `timeoutMs`

```js
PairRouter.start({
  viewSelector: '[data-pair-router-view]',
  activeClass: 'is-loading',
  preloadOnHover: true,
  timeoutMs: 12000
});
```

### `PairRouter.navigate(url, { pushState = true })`

```js
await PairRouter.navigate('/orders/42');
```

Router events:

* `pair:router:loading`
* `pair:router:navigated`
* `pair:router:error`

## PairSkeleton methods

Use [the scoped skeleton markup and lifecycle](PairUI.js#skeletons-for-an-area)
for new regions. The page-wide helpers below support existing
`data-skeleton` widgets and PairRouter integrations.

### `PairSkeleton.autoBind(options)`

```js
PairSkeleton.autoBind({
  startEvents: ['pair:router:loading'],
  stopEvents: ['pair:router:navigated', 'pair:router:error'],
  withStyles: true
});
```

### `PairSkeleton.show(root?)` / `PairSkeleton.hide(root?)`

```js
PairSkeleton.show(document);
setTimeout(() => PairSkeleton.hide(document), 500);
```

### `PairSkeleton.wrapPromise(promise, root?)`

```js
await PairSkeleton.wrapPromise(fetch('/api/slow-report'));
```

### `PairSkeleton.ensureStyles(cssText?)` / `PairSkeleton.defaultCss()`

```js
PairSkeleton.ensureStyles(PairSkeleton.defaultCss());
```

## PairDevice methods

### Capability map

```js
console.log(PairDevice.supports);
```

### `PairDevice.getCurrentPosition(options)`

```js
const pos = await PairDevice.getCurrentPosition({ enableHighAccuracy: true });
console.log(pos.coords.latitude, pos.coords.longitude);
```

### `PairDevice.openCamera(constraints)` + `attachStream(...)`

```js
const video = document.querySelector('#preview');
const stream = await PairDevice.openCamera({ video: { facingMode: 'environment' }, audio: false });
await PairDevice.attachStream(video, stream, { autoplay: true, muted: true });
```

### `PairDevice.stopCamera(stream)` / `PairDevice.stopStreamFromVideo(video)`

```js
const stream = await PairDevice.openCamera({ video: true, audio: false });
PairDevice.stopCamera(stream);

// or
PairDevice.stopStreamFromVideo(document.querySelector('#preview'));
```

### `PairDevice.queryPermission(name)` / `PairDevice.watchPermission(name, callback)`

```js
const state = await PairDevice.queryPermission('geolocation');
console.log('Current permission:', state);

const unwatch = await PairDevice.watchPermission('geolocation', (nextState) => {
  console.log('Permission changed:', nextState);
});

// later
if (unwatch) unwatch();
```

### `PairDevice.requestBluetooth(options)`

```js
const device = await PairDevice.requestBluetooth({
  filters: [{ services: ['battery_service'] }]
});
```

### `PairDevice.vibrate(pattern)`

```js
PairDevice.vibrate([60, 30, 60]);
```

## Backend helpers for manifest and SW config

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

## Important notes

* Service workers require HTTPS (except localhost).
* Keep pages usable without JS (progressive enhancement).
* Keep manifest linked in `<head>`.
* Use one service worker URL consistently across `PairPWA`, `PairPush`, and `PairPasskey`.
* Handle offline queue responses (`202 queued`) in frontend UX.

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
