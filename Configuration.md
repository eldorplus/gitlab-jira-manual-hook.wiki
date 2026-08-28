# Configuration

Copy `.env.example` to `.env` for local development.

## Queue

```dotenv
QUEUE_ENABLED=true
WORKER_POLL_INTERVAL=2
WORKER_BATCH_SIZE=10
WORKER_MAX_ATTEMPTS=5
WORKER_RETRY_BASE_SECONDS=2
```

## Elasticsearch

```dotenv
ELASTICSEARCH_ENABLED=true
ELASTICSEARCH_URL=https://elasticsearch.example.com:443
ELASTICSEARCH_API_KEY=replace-me
ELASTICSEARCH_INDEX_PREFIX=gitlab-pipelines
```

## OpenTelemetry

```dotenv
OTEL_ENABLED=true
OTEL_SERVICE_NAME=gitlab-jira-manual-hook
OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4317
OTEL_INSECURE=true
```
