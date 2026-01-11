# Pair framework: PairPush.js

`/assets/PairPush.js` is a small client-side helper that simplifies **Web Push Notifications** in Pair applications.

It provides a minimal API to:

- detect Web Push support (`isSupported()`);
- register the service worker (`registerServiceWorker()`);
- request notification permission (`requestPermission()`);
- subscribe/unsubscribe and **sync** the subscription with your backend (`subscribe()` / `unsubscribe()`).

PairPush is intentionally simple: it does not try to implement a full notification framework. It focuses on the few operations your app needs to manage push subscriptions.

---

## Why PairPush

Web Push requires several moving parts:

- Service Worker registration
- Permissions
- Push subscription (`PushManager.subscribe()`)
- Passing subscription data to your server
- Unsubscribing and cleaning the server-side state

PairPush standardizes those steps in a single file with a consistent interface.

---

## Installation

Place the file in your public assets:

- `public/assets/PairPush.js`

Include it in your main layout (before your page scripts):

```html
<script src="/assets/PairPush.js"></script>
```

PairPush is exposed as:

```js
window.PairPush
```

---

## Requirements

To use Web Push, your app typically needs:

- **HTTPS** (required by most browsers for service workers and push features).
- A working **service worker file** (default: `/sw.js`).
- A valid **VAPID public key** for push subscriptions.
- Backend endpoints to store/remove subscriptions:
  - `POST /push/subscribe` (default)
  - `POST /push/unsubscribe` (default)

> PairPush only handles client-side subscription management and sending data to your backend.  
> Delivering push messages (via your push provider / web-push library) is a server-side responsibility.

---

## Quick start

### 1) Create a service worker (`public/sw.js`)

Minimal example (shows a notification when a push message arrives):

```js
self.addEventListener('push', (event) => {
  const data = event.data ? event.data.json() : {};
  const title = data.title || 'Notification';
  const options = {
    body: data.body || '',
    icon: data.icon || undefined,
    data: data.data || {},
  };

  event.waitUntil(self.registration.showNotification(title, options));
});

// optional: react to click
self.addEventListener('notificationclick', (event) => {
  event.notification.close();
  const url = (event.notification.data && event.notification.data.url) || '/';
  event.waitUntil(clients.openWindow(url));
});
```

### 2) Register the SW, request permission, subscribe

```html
<script>
(async () => {

  // 1) check browser support
  if (!PairPush.isSupported()) {
    console.warn('Web Push not supported in this browser.');
    return;
  }

  // 2) register service worker
  await PairPush.registerServiceWorker('/sw.js');

  // 3) ask permission (must be triggered by a user gesture in many browsers)
  const permission = await PairPush.requestPermission();

  if (permission !== 'granted') {
    console.log('Notifications not granted:', permission);
    return;
  }

  // 4) subscribe and sync with backend
  const subscription = await PairPush.subscribe({
    vapidPublicKey: 'YOUR_VAPID_PUBLIC_KEY',
    subscribeUrl: '/push/subscribe',
  });

  console.log('Subscribed:', subscription.endpoint);

})();
</script>
```

---

## Backend endpoints

PairPush expects two endpoints (customizable via options):

### `POST /push/subscribe`

Receives:

```json
{
  "subscription": { "...": "PushSubscription object" }
}
```

Your backend should:
- associate the subscription with the authenticated user (or device/session),
- store `endpoint` + `keys` (p256dh, auth), and any metadata you need.

### `POST /push/unsubscribe`

Receives:

```json
{
  "endpoint": "https://push-service/.../endpoint"
}
```

Your backend should remove the subscription for that endpoint.

---

## API Reference

### `PairPush.isSupported(): boolean`

Checks whether the current browser supports the required APIs:

- `navigator.serviceWorker`
- `window.PushManager`

Example:

```js
if (!PairPush.isSupported()) {
  alert('Push notifications are not supported on this device/browser.');
}
```

---

### `PairPush.registerServiceWorker(swUrl = '/sw.js'): Promise<ServiceWorkerRegistration>`

Registers the service worker.

- Throws an error if push is not supported.

Example:

```js
await PairPush.registerServiceWorker('/sw.js');
```

---

### `PairPush.getPermission(): Promise<string>`

Returns the current notification permission status.

Possible values are typically:

- `default`
- `granted`
- `denied`

Example:

```js
const p = await PairPush.getPermission();
console.log('Permission:', p);
```

> Note: the method returns `Notification.permission` (synchronous property), but it is exposed as an async method for consistency.

---

### `PairPush.requestPermission(): Promise<string>`

Requests permission from the user.

In most browsers, this should be executed after a **user interaction** (e.g. button click).

Example:

```html
<button type="button" id="enablePush">Enable notifications</button>

<script>
document.getElementById('enablePush').addEventListener('click', async () => {
  const permission = await PairPush.requestPermission();
  console.log(permission);
});
</script>
```

---

### `PairPush.subscribe({ vapidPublicKey, subscribeUrl = '/push/subscribe' }): Promise<PushSubscription>`

Creates a push subscription via `registration.pushManager.subscribe()` and sends the subscription object to your backend.

Parameters:

- `vapidPublicKey` (required): your VAPID **public** key (URL-safe base64 string).
- `subscribeUrl` (optional): endpoint that stores the subscription.

Behavior:

1. Waits for `navigator.serviceWorker.ready`
2. Converts the VAPID public key to `Uint8Array`
3. Calls `pushManager.subscribe({ userVisibleOnly: true, applicationServerKey })`
4. Sends `POST subscribeUrl` with JSON `{ subscription }`
5. Returns the created subscription

Example:

```js
const subscription = await PairPush.subscribe({
  vapidPublicKey: window.APP_VAPID_PUBLIC_KEY,
  subscribeUrl: '/push/subscribe',
});
```

Error cases:

- Throws if Web Push is not supported
- Throws if `vapidPublicKey` is missing

---

### `PairPush.unsubscribe({ unsubscribeUrl = '/push/unsubscribe' } = {}): Promise<boolean>`

Unsubscribes from push notifications and notifies your backend.

Behavior:

1. If push is not supported → returns `false`
2. Gets service worker registration via `navigator.serviceWorker.ready`
3. Reads current subscription via `registration.pushManager.getSubscription()`
4. If no subscription exists → returns `false`
5. Sends `POST unsubscribeUrl` with JSON `{ endpoint }`
6. Calls `subscription.unsubscribe()` and returns its result

Example:

```js
const ok = await PairPush.unsubscribe({ unsubscribeUrl: '/push/unsubscribe' });

if (ok) {
  console.log('Unsubscribed');
}
```

---

## Notes and best practices

- Do not request permission on page load. Prefer an explicit “Enable notifications” button.
- Always handle `permission !== 'granted'`.
- Store subscriptions server-side per user/device and delete stale endpoints.
- Keep `/sw.js` in the public root (recommended) so its scope includes the entire site.
- Push messages must always result in a visible notification (`userVisibleOnly: true`).

---
