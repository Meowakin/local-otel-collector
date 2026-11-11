# local-otel-collector

A local OpenTelemetry Collector that forwards everything to Honeycomb. Apps (e.g. Polygon Defense) only need to emit OTLP to it; no collector code or API key lives in the app.

```
app --OTLP :4317 (gRPC) / :4318 (HTTP)--> Collector --> Honeycomb
```

## Run

```
cp .env.example .env      # add your HONEYCOMB_API_KEY (and EU endpoint if needed)
docker compose up -d
./scripts/smoke-test.sh   # sends one span; look for service "collector-smoke-test" in Honeycomb
docker compose logs -f otel-collector
```

## Point an app at it

```
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318      # HTTP/protobuf
# or  OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317 with OTEL_EXPORTER_OTLP_PROTOCOL=grpc
```

Config: `otel-collector.yaml`. Use an Ingest-capable Honeycomb API key.
