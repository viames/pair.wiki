# Pair framework: OpenTelemetryHttpExporter

`Pair\Services\OpenTelemetryHttpExporter` exports Pair observability spans to an OTLP/HTTP trace endpoint using JSON payloads.

It implements [`ObservabilityAdapter`](ObservabilityAdapter) and has no required OpenTelemetry SDK dependency. Use it when a project wants to send Pair spans to a collector, local agent, or compatible backend through HTTP.

## Configuration

```ini
OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=
OTEL_EXPORTER_OTLP_HEADERS=
OTEL_SERVICE_NAME=
OTEL_SERVICE_VERSION=
OTEL_TIMEOUT=10
OTEL_CONNECT_TIMEOUT=3
```

Notes:

* `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` is the full trace endpoint, typically ending in `/v1/traces`.
* `OTEL_EXPORTER_OTLP_HEADERS` accepts comma-separated `Name=value` pairs.
* `OTEL_SERVICE_NAME` falls back to `APP_NAME`.
* `OTEL_SERVICE_VERSION` falls back to `APP_VERSION`.

## Register the exporter

```php
use Pair\Core\AdapterKeys;
use Pair\Core\Application;
use Pair\Services\OpenTelemetryHttpExporter;

$app = Application::getInstance();
$app->setAdapter(AdapterKeys::OBSERVABILITY, new OpenTelemetryHttpExporter());
```

Using `AdapterKeys::OBSERVABILITY` also activates the [`Observability`](Observability) facade for the current process.

## Payload shape

The exporter sends one completed Pair span as an OTLP trace payload containing:

* `resourceSpans`
* `service.name`
* `service.version` when configured
* one instrumentation scope named `pair`
* one span with trace id, span id, start/end timestamps, attributes, and status

The Pair correlation ID is converted into a stable trace id.

## Operational notes

* Keep collector credentials in `OTEL_EXPORTER_OTLP_HEADERS`, not in code.
* Use `PAIR_OBSERVABILITY_TRACE_SAMPLE_RATE` to control volume before the exporter is called.
* Use a local collector or agent for production whenever possible.
* Avoid sending high-cardinality or sensitive custom attributes.

## OpenTelemetry references

* [OTLP specification](https://opentelemetry.io/docs/specs/otlp/)
* [OpenTelemetry tracing API](https://opentelemetry.io/docs/specs/otel/trace/api/)

See also: [Observability](Observability), [SentryObservabilityAdapter](SentryObservabilityAdapter), [Configuration file](Configuration-file).
