# Pair framework: OneSignalNotification

`Pair\Services\OneSignalNotification` sends push notifications through OneSignal APIs.

## When to use

Use this service for targeted or segmented push delivery from Pair backend processes.

Install `guzzlehttp/guzzle` in the application and set `ONE_SIGNAL_APP_ID` and
`ONE_SIGNAL_REST_API_KEY` in [the server environment](Configuration-file#onesignal).

If Guzzle is unavailable, the service logs the missing package. Send methods return `null` and cancellation returns `false`. A send response must decode to a JSON object.

## Main methods

* `send(array $userUuids, string|array $title, string|array $message, array $data = [], array $options = []): ?stdClass`
* `sendToUser(User $user, ...): ?stdClass`
* `sendToUsers(Collection|array $users, ...): ?stdClass`
* `sendToSegment(string $segment, ...): ?stdClass`
* `cancel(string $notificationId): bool`

## Implementation examples

### Send to a user UUID list

```php
$result = \Pair\Services\OneSignalNotification::send(
    ['u_42', 'u_73'],
    ['en' => 'Shipment update'],
    ['en' => 'Your order is on the way'],
    ['orderId' => 2241],
    ['url' => '/orders/2241']
);
```

### Send to a segment

```php
\Pair\Services\OneSignalNotification::sendToSegment(
    'Active Users',
    'Promo',
    'Weekend offer is now live',
    ['campaign' => 'wknd-2026']
);
```

## Common pitfalls

* Pair logs missing credentials and API request failures. Sends can return
  `null`, and cancellation can return `false`.
* Avoid oversized payloads in `data`.

See also: [PushDispatcher](PushDispatcher), [Notification](Notification), [PWA](PWA).
