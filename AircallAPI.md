# Pair framework: Aircall API integration

This page documents how to integrate Aircall REST APIs in Pair applications using `Pair\Services\AircallClient`.

## Scope

Use this integration when backend code must:

* sync contacts and users between systems
* fetch calls for reporting/automation
* manage teams, tags, and numbers
* configure webhooks
* send messages from Aircall numbers

## Requirements

* Aircall API credentials (`api_id`, `api_token`)
* Pair env variables:
  * `AIRCALL_API_ID`
  * `AIRCALL_API_TOKEN`
  * optional tuning: `AIRCALL_API_HOST`, `AIRCALL_TIMEOUT`, `AIRCALL_CONNECT_TIMEOUT`, `AIRCALL_MAX_RETRIES`, `AIRCALL_RETRY_DELAY_MS`

## Client setup

```php
use Pair\Services\AircallClient;

$aircall = new AircallClient();
```

Custom transport profile:

```php
$aircall = new AircallClient(
    timeout: 30,
    maxRetries: 3,
    retryDelayMs: 750,
    connectTimeout: 8
);
```

## Authentication and transport behavior

`AircallClient` uses Basic Auth with `AIRCALL_API_ID` and `AIRCALL_API_TOKEN`.

Behavior:

* validates credentials during construction
* uses `https://api.aircall.io` by default
* retries transient failures (`429`, network, selected `5xx`)
* respects `Retry-After` headers
* validates numeric IDs in helper methods

## Method groups

The client includes wrappers for these domains.

### Contacts

* `getContacts()`, `getContact()`, `createContact()`, `updateContact()`, `deleteContact()`
* `addContactEmail()`, `updateContactEmail()`, `deleteContactEmail()`
* `addContactPhoneNumber()`, `updateContactPhoneNumber()`, `deleteContactPhoneNumber()`
* `searchContacts()`, `getAllContacts()`

### Calls

* `getCalls()`, `getCall()`, `searchCalls()`, `getAllCalls()`
* `archiveCall()`, `unarchiveCall()`, `transferCall()`
* `pauseCallRecording()`, `resumeCallRecording()`, `deleteCallRecording()`, `deleteCallVoicemail()`
* `getCallSummary()`, `getCallTranscription()`, `getCallSentiments()`, `getCallTopics()`

### Users, teams, tags

* users: `getUsers()`, `getUsersV2()`, `getUser()`, `getUserV2()`, `createUser()`, `createUserV2()`, `updateUser()`, `updateUserV2()`, `deleteUser()`
* teams: `getTeams()`, `createTeam()`, `addUserToTeam()`, `removeUserFromTeam()`, `deleteTeam()`
* tags: `getTags()`, `createTag()`, `updateTag()`, `deleteTag()`, `addCallTag()`, `removeCallTag()`

### Numbers, messaging, webhooks, dialer

* numbers: `getNumbers()`, `getNumber()`, `updateNumber()`, `getAllNumbers()`
* messaging: `sendMessage()`, `sendMessageInAgentConversation()`
* webhooks: `getWebhooks()`, `createWebhook()`, `updateWebhook()`, `deleteWebhook()`, `getAllWebhooks()`
* dialer: `getDialerCampaign()`, `createDialerCampaign()`, `deleteDialerCampaign()`

### Generic helpers

* `raw(method, path, query = [], body = null)`
* `getAll(path, query = [], collectionKey = null, maxPages = 100)`
* collection helpers: `getAllTags()`, `getAllTeams()`, `getAllUsers()`, `getAllUsersV2()`

## Practical examples

### 1) Contacts incremental sync

```php
$contacts = $aircall->getAllContacts([
    'from' => '2026-02-01',
    'to' => '2026-02-26',
    'per_page' => 100,
], maxPages: 40);

foreach ($contacts as $row) {
    $remoteId = (int)($row['id'] ?? 0);
    if ($remoteId < 1) {
        continue;
    }

    // upsert in your local DB
}
```

### 2) Create + enrich + patch contact

```php
$created = $aircall->createContact([
    'first_name' => 'Ada',
    'last_name' => 'Lovelace',
    'phone_numbers' => [
        ['label' => 'work', 'value' => '+12025550123']
    ]
]);

$contactId = (int)($created['contact']['id'] ?? 0);

if ($contactId > 0) {
    $aircall->addContactEmail($contactId, [
        'label' => 'work',
        'value' => 'ada@example.com'
    ]);

    $aircall->updateContact($contactId, [
        'last_name' => 'Byron Lovelace'
    ]);
}
```

### 3) Calls query + archive flow

```php
$calls = $aircall->getCalls([
    'from' => '2026-02-20',
    'to' => '2026-02-26',
    'per_page' => 50,
]);

foreach (($calls['calls'] ?? []) as $call) {
    $callId = (int)($call['id'] ?? 0);
    if ($callId < 1) {
        continue;
    }

    if (($call['missed_call_reason'] ?? null) === 'abandoned_in_ivr') {
        $aircall->archiveCall($callId);
    }
}
```

### 4) Call analytics/transcription helpers

```php
$callId = 123456789;

$summary = $aircall->getCallSummary($callId);
$transcription = $aircall->getCallTranscription($callId);
$sentiments = $aircall->getCallSentiments($callId);
$topics = $aircall->getCallTopics($callId);
```

### 5) User provisioning (v2)

```php
$newUser = $aircall->createUserV2([
    'first_name' => 'Jane',
    'last_name' => 'Doe',
    'email' => 'jane.doe@example.com'
]);

$userId = (int)($newUser['user']['id'] ?? 0);

if ($userId > 0) {
    $aircall->updateUserV2($userId, [
        'available' => true
    ]);
}
```

### 6) Team and tag workflow

```php
$team = $aircall->createTeam(['name' => 'Sales EMEA']);
$teamId = (int)($team['team']['id'] ?? 0);

if ($teamId > 0) {
    $aircall->addUserToTeam($teamId, 10101);
}

$tag = $aircall->createTag(['name' => 'vip-lead']);
$tagId = (int)($tag['tag']['id'] ?? 0);

if ($tagId > 0) {
    $aircall->addCallTag(987654321, $tagId);
}
```

### 7) Outbound messaging

```php
$aircall->sendMessage(123456, [
    'to' => '+12025550100',
    'content' => 'Your request has been processed.'
]);
```

Agent conversation:

```php
$aircall->sendMessageInAgentConversation(123456, [
    'conversation_id' => 'abc123',
    'content' => 'Internal follow-up sent.'
]);
```

### 8) Webhook bootstrap

```php
$existing = $aircall->getAllWebhooks(['per_page' => 100], maxPages: 10);

$targetUrl = 'https://example.com/api/aircall/webhook';
$match = null;

foreach ($existing as $hook) {
    if (($hook['url'] ?? '') === $targetUrl) {
        $match = $hook;
        break;
    }
}

if (!$match) {
    $aircall->createWebhook([
        'url' => $targetUrl,
        'events' => ['call.created', 'call.ended']
    ]);
}
```

### 9) Raw endpoint fallback

Use when a new endpoint is not yet wrapped.

```php
// v1 auto-prefix when path is missing version
$v1 = $aircall->raw('GET', '/calls', ['page' => 1]);

// explicit v2 path
$v2 = $aircall->raw('GET', '/v2/users', ['page' => 1]);
```

## Webhook receiver pattern in Pair

```php
public function aircallWebhookAction(): void
{
    $this->requireJsonPost();
    $payload = $this->request->json();

    $event = (string)($payload['event'] ?? '');
    $eventId = (string)($payload['id'] ?? '');

    if ($event === '' || $eventId === '') {
        \Pair\Api\ApiResponse::error('BAD_REQUEST', ['detail' => 'Invalid payload']);
    }

    // Persist event first, enforce idempotency by eventId, enqueue heavy jobs.
    \Pair\Api\ApiResponse::respond(['ok' => true], 202);
}
```

## Error handling pattern

```php
use Pair\Exceptions\PairException;

try {
    $result = $aircall->getContact(123);
} catch (PairException $e) {
    // log status/code/body when available, without leaking secrets
    // map to a stable app-level code
    throw $e;
}
```

Recommended classification:

* retryable: network failures, `429`, transient `5xx`
* non-retryable: auth, permission, validation, malformed requests

## Pagination and sync safeguards

* keep `maxPages` bounded
* always filter by time window when possible
* store checkpoints (`last_synced_at`, last processed ID)
* avoid full-account synchronous imports in request/response endpoints

## Production checklist

* credentials only in `.env` or secret manager
* retry profile tuned to workload
* dashboards/alerts for sustained `429` or `5xx`
* webhook consumers are idempotent
* integration logs redact tokens and PII where required

## Related pages

* [AircallClient](AircallClient)
* [API](API)
* [ApiController](ApiController)
* [Request](Request)
* [ApiResponse](ApiResponse)
* [Idempotency](Idempotency)
* [ErrorCodes](ErrorCodes)
