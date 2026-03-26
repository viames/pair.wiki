# Pair framework: AircallClient

`Pair\Services\AircallClient` is Pair's service wrapper for the Aircall REST API. Use this page as the method reference. For end-to-end integration patterns such as sync jobs, webhooks, and production error handling, continue with [AircallAPI](AircallAPI).

## When to use

Use `AircallClient` when backend code must work with Aircall resources such as:

* contacts
* calls and call analytics
* users, teams, and tags
* numbers and messaging configuration
* webhooks
* dialer campaigns

## Configuration

Environment variables:

* `AIRCALL_API_ID` (required)
* `AIRCALL_API_TOKEN` (required)
* `AIRCALL_API_HOST` (optional, default `https://api.aircall.io`)
* `AIRCALL_BASE_URL` (optional fallback for host)
* `AIRCALL_TIMEOUT` (optional, default `20`)
* `AIRCALL_CONNECT_TIMEOUT` (optional, default `10`)
* `AIRCALL_MAX_RETRIES` (optional, default `2`)
* `AIRCALL_RETRY_DELAY_MS` (optional, default `500`)

Constructor signature:

```php
new \Pair\Services\AircallClient(
    ?string $apiId = null,
    ?string $apiToken = null,
    ?string $apiHost = null,
    ?int $timeout = null,
    ?int $maxRetries = null,
    ?int $retryDelayMs = null,
    ?int $connectTimeout = null
)
```

Minimal setup:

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

## Main methods (deep dive)

### 1) Transport and pagination helpers: `raw()`, `getAll()`, `activeLocalCooldownUntil()`

These methods are the foundation for everything else.

* `raw()` sends a direct HTTP request through the same auth, retry, and exception logic used by the typed helpers.
* `getAll()` follows paginated `next_page_link` metadata and merges items into one array.
* `activeLocalCooldownUntil()` lets scheduled jobs check whether Pair has already entered a local cooldown after an Aircall `429`.

```php
use Pair\Services\AircallClient;

$cooldownUntil = AircallClient::activeLocalCooldownUntil();

if ($cooldownUntil > time()) {
    return;
}

$users = $aircall->getAll('/v2/users', ['per_page' => 100], 'users', 20);
```

```php
// v1 is auto-prefixed when the path has no explicit version
$v1Users = $aircall->raw('GET', '/users', ['page' => 1]);

// explicit v2 path
$v2Users = $aircall->raw('GET', '/v2/users', ['page' => 1]);
```

### 2) Contacts lifecycle

The contact API is the most common write flow:

* `getContacts()`, `getContact()`, `searchContacts()`, `getAllContacts()`
* `createContact()`, `updateContact()`, `deleteContact()`
* `addContactEmail()`, `updateContactEmail()`, `deleteContactEmail()`
* `addContactPhoneNumber()`, `updateContactPhoneNumber()`, `deleteContactPhoneNumber()`

```php
$created = $aircall->createContact([
    'first_name' => 'Ada',
    'last_name' => 'Lovelace',
    'phone_numbers' => [
        ['label' => 'work', 'value' => '+12025550123'],
    ],
]);

$contactId = (int)($created['contact']['id'] ?? 0);

if ($contactId > 0) {
    $aircall->addContactEmail($contactId, [
        'label' => 'work',
        'value' => 'ada@example.com',
    ]);

    $aircall->updateContact($contactId, [
        'last_name' => 'Byron Lovelace',
    ]);
}
```

Incremental read example:

```php
$contacts = $aircall->getAllContacts([
    'from' => '2026-03-01',
    'to' => '2026-03-26',
    'per_page' => 100,
], maxPages: 20);
```

### 3) Calls and analytics

For call-heavy integrations, the main methods are:

* `getCalls()`, `getCall()`, `searchCalls()`, `getAllCalls()`
* `archiveCall()`, `unarchiveCall()`, `transferCall()`
* `pauseCallRecording()`, `resumeCallRecording()`, `deleteCallRecording()`, `deleteCallVoicemail()`
* analytics helpers such as `getCallSummary()`, `getCallTranscription()`, `getCallSentiments()`, `getCallTopics()`

```php
$calls = $aircall->getCalls([
    'from' => '2026-03-20',
    'to' => '2026-03-26',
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

```php
$callId = 123456789;

$summary = $aircall->getCallSummary($callId);
$transcription = $aircall->getCallTranscription($callId);
$sentiments = $aircall->getCallSentiments($callId);
$topics = $aircall->getCallTopics($callId);
```

### 4) Users, teams, and tags

This group is typically used for provisioning and reporting:

* users: `getUsers()`, `getUsersV2()`, `getUser()`, `getUserV2()`, `createUser()`, `createUserV2()`, `updateUser()`, `updateUserV2()`, `deleteUser()`
* teams: `getTeams()`, `createTeam()`, `addUserToTeam()`, `removeUserFromTeam()`, `deleteTeam()`
* tags: `getTags()`, `createTag()`, `updateTag()`, `deleteTag()`, `addCallTag()`

```php
$newUser = $aircall->createUserV2([
    'first_name' => 'Jane',
    'last_name' => 'Doe',
    'email' => 'jane.doe@example.com',
]);

$userId = (int)($newUser['user']['id'] ?? 0);

if ($userId > 0) {
    $team = $aircall->createTeam(['name' => 'Sales EMEA']);
    $teamId = (int)($team['team']['id'] ?? 0);

    if ($teamId > 0) {
        $aircall->addUserToTeam($teamId, $userId);
    }

    $aircall->updateUserV2($userId, ['available' => true]);
}
```

### 5) Numbers and messaging

Common methods:

* `getNumbers()`, `getNumber()`, `getAllNumbers()`, `updateNumber()`
* `sendMessage()`, `sendMessageInAgentConversation()`
* `createMessageNumberConfiguration()`, `fetchMessageNumberConfiguration()`, `deleteMessageNumberConfiguration()`
* `updateNumberMessages()`, `updateNumberMusic()`

```php
$aircall->createMessageNumberConfiguration(123456, [
    'enabled' => true,
]);

$aircall->sendMessage(123456, [
    'to' => '+12025550100',
    'content' => 'Your request has been processed.',
]);
```

```php
$aircall->sendMessageInAgentConversation(123456, [
    'conversation_id' => 'abc123',
    'content' => 'Internal follow-up sent.',
]);
```

### 6) Webhooks and dialer campaigns

These helpers cover operational setup:

* webhooks: `getWebhooks()`, `getWebhook()`, `getAllWebhooks()`, `createWebhook()`, `updateWebhook()`, `deleteWebhook()`
* dialer: `getDialerCampaign()`, `createDialerCampaign()`, `deleteDialerCampaign()`, `getDialerCampaignPhoneNumbers()`, `addPhoneNumberToDialerCampaign()`, `removePhoneNumberFromDialerCampaign()`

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
        'events' => ['call.created', 'call.ended'],
    ]);
}
```

## Current transport behavior you should know

The current Pair implementation has a few important details that affect production behavior:

* all helper methods validate positive numeric IDs before sending the request
* `429` responses do not trigger automatic retries; the client stores a local cooldown marker and throws `AircallRateLimitException`
* `404`, `410`, and `422` are mapped to `AircallResourceUnavailableException`
* transient `5xx` responses are retried up to `AIRCALL_MAX_RETRIES`
* cURL transport failures are retried up to `AIRCALL_MAX_RETRIES`
* `Retry-After` is honored when present
* boolean query parameters are normalized recursively to the strings `true` and `false` before `http_build_query()`
* if the path passed to `raw()` does not include `/vN/`, the client prefixes `/v1`

Recommended catch order:

```php
use Pair\Exceptions\AircallRateLimitException;
use Pair\Exceptions\AircallResourceUnavailableException;
use Pair\Exceptions\PairException;

try {
    $contact = $aircall->getContact(123);
} catch (AircallRateLimitException $e) {
    // stop the batch and retry later
} catch (AircallResourceUnavailableException $e) {
    // resource missing, deleted, or temporarily unavailable
} catch (PairException $e) {
    // credentials, invalid payload, invalid JSON, generic Aircall error
}
```

## Secondary methods (short reference)

Calls and advanced analytics:

* `getCallActionItems()` returns action items for a call.
* `getCallCustomSummary()` reads the custom summary result.
* `getCallEvaluations()` reads evaluation payloads.
* `getCallInsightCards()` posts insight-card generation payloads.
* `getCallPlaybookResult()` reads playbook output.
* `getCallRealtimeTranscription()` reads realtime transcription data.

Numbers, messaging, and user activity:

* `fetchMessage()` reads a single message by message ID.
* `getNumberRegistrationStatus()` reads registration state for a number.
* `checkUserAvailability()` and `getUserAvailabilities()` expose user availability endpoints.
* `getUserNumbersV2()` reads numbers attached to a v2 user.
* `startOutboundCallFromUser()` starts an outbound call for a user.
* `dialPhoneNumberInPhone()` triggers the dial action in the user's phone app.

Company and unsupported integration endpoints:

* `getCompany()` returns company details.
* `getIntegrations()`, `getIntegration()`, `enableIntegration()`, and `disableIntegration()` currently throw `PairException` because those Aircall endpoints require OAuth rather than Basic Auth.

## Common pitfalls

* Missing credentials (`AIRCALL_API_ID` / `AIRCALL_API_TOKEN`) throw `PairException` with `ErrorCodes::AIRCALL_ERROR`.
* Treating `429` like a normal retryable error inside a tight loop; the current client deliberately raises a specific exception so the caller can stop.
* Assuming a custom `raw()` path uses v2 automatically; if you need v2, pass `/v2/...` explicitly.
* Trusting external response shape without checking keys before reading nested data.
* Using very large `maxPages` values in synchronous request/response code paths.

See also: [AircallAPI](AircallAPI), [API](API), [Request](Request), [ApiResponse](ApiResponse), [PairException](PairException), [ErrorCodes](ErrorCodes).
