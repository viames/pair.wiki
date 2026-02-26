# Pair framework: AircallClient

`Pair\Services\AircallClient` is a comprehensive Aircall REST client for Pair applications.

## When to use

Use this service when backend code must integrate with Aircall entities (calls, contacts, users, numbers, teams, tags, webhooks, dialer campaigns, messaging).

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

## Main method groups

Contacts:

* `getContacts()`, `getContact()`, `createContact()`, `updateContact()`, `deleteContact()`
* `addContactEmail()`, `updateContactEmail()`, `deleteContactEmail()`
* `addContactPhoneNumber()`, `updateContactPhoneNumber()`, `deleteContactPhoneNumber()`
* `searchContacts()`, `getAllContacts()`

Calls:

* `getCalls()`, `getCall()`, `getAllCalls()`, `searchCalls()`
* `archiveCall()`, `unarchiveCall()`, `transferCall()`
* `pauseCallRecording()`, `resumeCallRecording()`, `deleteCallRecording()`, `deleteCallVoicemail()`
* analytics/transcription helpers like `getCallSummary()`, `getCallTranscription()`, `getCallSentiments()`, `getCallTopics()`

Users, teams, tags, numbers, webhooks, dialer campaigns:

* `getUsers()`, `getUsersV2()`, `getUser()`, `getUserV2()`, `createUser()`, `createUserV2()`, `updateUser()`, `updateUserV2()`, `deleteUser()`
* `getTeams()`, `createTeam()`, `addUserToTeam()`, `removeUserFromTeam()`, `deleteTeam()`
* `getTags()`, `createTag()`, `updateTag()`, `deleteTag()`, `addCallTag()`, `removeCallTag()`
* `getNumbers()`, `getNumber()`, `updateNumber()`, `sendMessage()`, `sendMessageInAgentConversation()`
* `getWebhooks()`, `createWebhook()`, `updateWebhook()`, `deleteWebhook()`
* `getDialerCampaign()`, `createDialerCampaign()`, `deleteDialerCampaign()`

Generic helpers:

* `raw(string $method, string $path, array $query = [], ?array $body = null): array`
* `getAll(string $path, array $query = [], ?string $collectionKey = null, int $maxPages = 100): array`
* collection shortcuts: `getAllNumbers()`, `getAllTags()`, `getAllTeams()`, `getAllUsers()`, `getAllUsersV2()`, `getAllWebhooks()`

## Implementation examples

### Basic client setup

```php
$aircall = new \Pair\Services\AircallClient();
```

### Setup with custom timeout/retry profile

```php
$aircall = new \Pair\Services\AircallClient(
    timeout: 30,
    maxRetries: 3,
    retryDelayMs: 750,
    connectTimeout: 8
);
```

### Retrieve all contacts across pages

```php
$contacts = $aircall->getAllContacts([
    'per_page' => 100,
], maxPages: 50);
```

### Create and then update a contact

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
    $aircall->updateContact($contactId, [
        'last_name' => 'Byron Lovelace'
    ]);
}
```

### Send SMS from an Aircall number

```php
$result = $aircall->sendMessage(123456, [
    'to' => '+12025550100',
    'content' => 'Your ticket has been updated'
]);
```

### Call non-covered endpoint with `raw()`

```php
// v1 is auto-prefixed when missing in path
$v1Users = $aircall->raw('GET', '/users', ['page' => 1]);

// explicit v2 path
$v2Users = $aircall->raw('GET', '/v2/users', ['page' => 1]);
```

## Behavior notes

* IDs are validated (`< 1` raises `PairException`).
* Transient HTTP failures are retried based on configured retry policy.
* `Retry-After` is honored when returned by the API.
* Pagination helpers merge list pages into one array.

## Common pitfalls

* Missing credentials (`AIRCALL_API_ID` / `AIRCALL_API_TOKEN`) throws `PairException` with `ErrorCodes::AIRCALL_ERROR`.
* Using wrong API version path assumptions (`/v1` vs `/v2`) in custom `raw()` requests.
* Trusting external response payload shape without key checks.
* Fetching very large datasets with excessive `maxPages` in synchronous request paths.

See also: [AircallAPI](AircallAPI), [API](API), [Request](Request), [ApiResponse](ApiResponse), [PairException](PairException), [ErrorCodes](ErrorCodes).
