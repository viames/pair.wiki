# Pair framework: Integrations

Pair supports a broad set of external services without making integrations feel like a separate subsystem bolted onto the framework.

Pair v4 extension packages should use **Runtime Extensions**: explicit registrations through [`RuntimeExtensionInterface`](RuntimeExtensionInterface) and [`AdapterRegistry`](AdapterRegistry). The core does not auto-discover provider packages.

This is separate from **Installable Packages**, the ZIP/manifest package mechanism used for module, template, provider, and custom package installation through [`InstallablePackage`](InstallablePackage) and [`InstallablePackageRecord`](InstallablePackageRecord).

This area is a plus of the framework, but it should be read as a family of equal capabilities:

* storage and file delivery
* social authentication
* maps, geocoding, and places
* mail delivery
* payments
* AI
* anti-bot
* search
* Supabase bridge workflows
* messaging and notifications

Use this page as the hub for choosing the right integration page and understanding how these services fit into Pair projects.

## Shared service contracts

A Runtime Extension can publish any implementation of a `Pair\Contracts` interface. Consumers select the operation they need and ask the [registry](AdapterRegistry) to check its type.

| `AdapterKeys` constant | Interface | Operation | Built-in implementations |
| --- | --- | --- | --- |
| `MAILER` | `MailTransportInterface` | `checkConfig()` and `send()` | SmtpMailer, AmazonSes, Sendmail, ResendMailer |
| `STORAGE` | `FileStorageInterface` | `put()` | AmazonS3 |
| `AI` | `TextGeneratorInterface` | `createTextResponse()` | OpenAIClient, ClaudeClient, GeminiClient |
| `EMBEDDINGS` | `EmbeddingInterface` | `embedText()` | OpenAIClient, GeminiClient |
| `NOTIFICATIONS` | `TextMessengerInterface` | `sendText()` | TelegramBotClient, WhatsAppCloudClient |
| `PAYMENTS` | `CheckoutInterface` | `createCheckoutSession()` | StripeGateway |

For example, an extension can register an AI client at startup and let the first consumer create it.

```php
use Pair\Contracts\TextGeneratorInterface;
use Pair\Core\AdapterKeys;
use Pair\Services\GeminiClient;

$app->adapters()->setFactory(AdapterKeys::AI, static fn() => new GeminiClient());

// At the point of use, with the selected provider configured
$generator = $app->adapters()->require(AdapterKeys::AI, TextGeneratorInterface::class);
$answer = $generator->createTextResponse($prompt);
```

Pair never chooses an alternative provider when a call fails. Keep credentials, SDK dependencies and provider-specific options in the extension. Direct construction and the existing concrete APIs remain available. An application can register an in-memory implementation for tests.

The common calls cover a single text prompt, one embedding, a local file and destination key, a message to one address, mail delivery or a hosted checkout URL. Message addresses, response fields, checkout line items and optional parameters follow the selected provider's format. Keep embeddings from different models separate. Verify payment completion through the payment provider. Registering a service does not route [Logger](Logger) alerts to it.

## How to read this area

Integration pages in the wiki usually fall into one of these shapes:

* service reference page
  Focused on constructor, main methods, configuration, and common usage.
* low-level client/helper page
  Useful when a higher-level service is built on top of a reusable transport layer.
* integration cookbook page
  Focused on architecture patterns, jobs, webhooks, background sync, and production behavior.

Not every external service needs all three layers. Some integrations are naturally small and need one reference page; others are split into multiple pages because the implementation has both transport and project-level integration concerns.

## Service map

### Storage and file delivery

* [AmazonS3](AmazonS3)
  Server-side wrapper for S3-compatible object storage operations.

### Social authentication

* [SocialAuth](SocialAuth)
  OAuth/OIDC helper for Google, Apple, Microsoft, WhatsApp, and custom provider sign-in flows.

### Maps, geocoding, and places

* [OpenStreetMap](OpenStreetMap)
  Browser-side helper and bundled asset for dependency-free marker maps using OpenStreetMap tiles.
* [GoogleMaps](GoogleMaps)
  Browser-side helper for loading Pair's Google Maps assets and frontend integration.
* [GoogleMapsClient](GoogleMapsClient)
  Low-level HTTP client shared by the server-side Google Maps services.
* [GoogleGeocoder](GoogleGeocoder)
  Server-side geocoding wrapper.
* [GooglePlacesService](GooglePlacesService)
  Server-side Places API wrapper.
* [GoogleAddress](GoogleAddress)
  Form/input-oriented integration for address autocomplete and maps-assisted UX.

### Mail delivery

* [Mailer](Mailer)
  Base abstraction for mail senders.
* [Sendmail](SendMail)
  Concrete mail service using a sendmail-style transport.
* [SmtpMailer](SmtpMailer)
  Concrete SMTP-based mailer.
* [AmazonSes](AmazonSes)
  AWS SES mail sender implementation.
* [ResendMailer](ResendMailer)
  Optional HTTP-only Resend mailer for transactional emails, tags, idempotency, and webhook events.

### Payments

* [StripeGateway](StripeGateway)
  Optional payments gateway for Checkout Sessions, embedded checkout, Customer Portal, PaymentIntents, and webhook verification.

### AI

* [OpenAIClient](OpenAIClient)
  Optional AI client for Responses API calls, embeddings, and Realtime client secrets.
* [GeminiClient](GeminiClient)
  Optional AI client for Gemini native `generateContent` calls, chat-style transcripts, and embeddings.
* [ClaudeClient](ClaudeClient)
  Optional AI client for Claude Messages API calls and chat-style transcripts.

### Anti-bot

* [HumanChallenge](HumanChallenge)
  Provider-neutral anti-bot helper for Pair forms. It can select Cloudflare Turnstile or Google reCAPTCHA from configuration and exposes one rendering and validation API.
* [CloudflareTurnstile](CloudflareTurnstile)
  Optional Turnstile helper for browser widgets and server-side token validation on public forms and API writes.
* [GoogleRecaptcha](GoogleRecaptcha)
  Optional Google reCAPTCHA helper used by HumanChallenge when the CAPTCHA provider is selected.

### Search

* [MeilisearchClient](MeilisearchClient)
  Optional search client for indexing read models, filtered and faceted search, pagination, and vector/hybrid search payloads.

### Supabase bridge workflows

* [SupabaseClient](SupabaseClient)
  Optional server-side bridge for Supabase Storage, Auth lookup, PostgREST/RPC, and Realtime URL construction without replacing Pair ORM or auth.

### Messaging and notifications

* [TelegramBotClient](TelegramBotClient)
  Main Telegram Bot API client for generic calls, webhook helpers, messaging, and file downloads.
* [WhatsAppCloudClient](WhatsAppCloudClient)
  WhatsApp Cloud API client for outbound messaging, media handling, webhook verification, and normalized events.

### Reports and exports

* [Report](Report)
  CSV and XLSX exports. XLSX generation uses the optional PhpSpreadsheet package or the external CSV conversion path documented on that page.

## Choosing the right page

Use [Integrations](Integrations) when:

* you want the overview of supported external services
* you need to decide which page to read first
* you want a neutral map of the integration surface of Pair

Use a service reference page when:

* you already know the provider
* you need constructor details, config, and method-level examples

Use an integration cookbook page when:

* the provider needs background sync, webhooks, retries, or production architecture guidance

Some integrations keep webhook and operational guidance directly in the class page, as happens with [WhatsAppCloudClient](WhatsAppCloudClient). This is a documentation-shape choice, not a signal that one provider is more central to Pair than the others.

## Common integration pattern in Pair

Across services, the recurring structure is usually:

* a framework service/helper that wraps the external provider
* optional project service classes that map provider behavior to domain behavior
* controllers, jobs, or workers that call the project service

This keeps Pair controllers thin and isolates provider-specific behavior where it belongs.

For new optional packages, prefer this shape:

* provider SDK dependency stays in the extension package
* application bootstrap registers the Runtime Extension explicitly
* the Runtime Extension publishes instances through `Application::setAdapter(...)` or factories through `$app->adapters()->setFactory(...)`
* API examples return explicit `ResponseInterface` objects
* secrets are read from `.env` and never logged

## Related pages

* [Home](Home)
* [API](API)
* [SocialAuth](SocialAuth)
* [RuntimeExtensionInterface](RuntimeExtensionInterface)
* [AdapterRegistry](AdapterRegistry)
* [Schedule](Schedule)
* [Request](Request)
* [ApiResponse](ApiResponse)
