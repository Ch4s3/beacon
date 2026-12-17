# Beacon

Beacon adds application tracing to March. Record operations as spans, explore them in an embedded dashboard, or export them to an OpenTelemetry Collector.

## Install

Add Beacon to your `forge.toml`:

```toml
[dependencies]
beacon = { registry = "forge", version = "0.2.0", grant = ["IO.Clock", "IO.Random", "IO.Mut"] }
```

## Record a span

Open a named store once and pass it to your instrumentation and dashboard. Use `Beacon.with_span` around operations that return a `Result`:

```march
fn check_inventory(store : Beacon.Store.Store, parent : Option(Beacon.Context)) : Result(String, String) do
  Beacon.with_span(
    parent,
    "inventory.check",
    Beacon.Internal,
    [],
    fn span -> Beacon.Store.record(store, span),
    fn _ -> Ok("available")
  )
end
```

Call `Beacon.Store.open("inventory:traces")` to open the store. Pass `None` to start a root span, or pass the current context to create a child. The callback receives the new context for nested work. Beacon records a failed span when the callback returns `Err` and returns the original result.

Use `Beacon.start` and `Beacon.finish` when you need to time an operation explicitly. Carry W3C trace context across service boundaries with `Beacon.Propagation.parse` and `Beacon.Propagation.headers`. Use stable operation names and keep secrets out of attributes.

## Capture request parameters

Request data capture is opt-in. Pass a list of field rules to
`Beacon.RequestCapture.path_params`, `query_params`, or `body_fields` and
append the resulting attributes to the finished server span. For example:

```march
let fields = Beacon.RequestCapture.query_params(
  [("page", Beacon.RequestCapture.Keep), ("invite", Beacon.RequestCapture.Redact)],
  raw_query
)
```

`Keep` records the value, `Redact` records a placeholder, and `Drop` omits
the field. Unlisted fields are dropped. Rules are case-insensitive and stricter
rules take precedence. Path capture uses named segments from the matched
route template. Body capture supports form fields and top-level JSON
scalars; pass an empty rule list to omit the body. Apply the policy before
sending the span to a store or exporter. The span inspector groups captured
URL parameters and body fields separately.

## Embed the dashboard

Serve `Beacon.Dashboard.render_filtered` from an authenticated route and pass the same store used by your instrumentation. The dashboard includes trace search, attribute filters, request and latency timelines, and a waterfall with span details.

The built-in store retains up to 256 completed spans per process for up to 30 minutes. Dashboard counts and percentiles describe the retained sample. Applications can provide correlated logs using trace and span IDs, and can serve live snapshots using Beacon’s render-update APIs.

## Export to OpenTelemetry

From the extracted Beacon source directory, start a local Collector. The command mounts the included `examples/otel-collector.yaml` file.

```sh
docker run --rm -p 127.0.0.1:4318:4318 \
  -v "$PWD/examples/otel-collector.yaml:/etc/otelcol/config.yaml:ro" \
  ghcr.io/open-telemetry/opentelemetry-collector-releases/opentelemetry-collector:0.167.0
```

Set `OTEL_EXPORTER_OTLP_ENDPOINT=http://127.0.0.1:4318` and start the worker with `Beacon.Otlp.from_env("inventory")` and `Beacon.Otlp.start(config, store, control)`. The control argument is a named `Vault(Int)`. For export, also grant Beacon `IO.Process`, `IO.Spawn`, `IO.NetConnect`, `IO.NetConnect.TLS`, and `IO.FileRead`.

- `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` takes precedence and uses the full URL as supplied. Beacon appends `/v1/traces` to the base endpoint.
- `OTEL_SERVICE_NAME` sets the service resource name. Configure collector headers with `OTEL_EXPORTER_OTLP_HEADERS` or the traces-specific `OTEL_EXPORTER_OTLP_TRACES_HEADERS`.
- `Beacon.Otlp.flush` waits for pending batches up to a timeout. Call `Beacon.Otlp.stop` during shutdown.

Beacon exports traces using OTLP over HTTP with JSON encoding.

## Adapters

- `beacon-bastion` traces incoming HTTP requests.
- `beacon-depot` traces database operations while keeping SQL text and bind values out of spans.
- `beacon-silo` traces object reads.
