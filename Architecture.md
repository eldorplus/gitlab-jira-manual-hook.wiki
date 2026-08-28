# Architecture

```text
GitLab Job/Pipeline Webhooks
          |
        FastAPI
          |
   Policy / Idempotency
          |
     PostgreSQL
    Queue + DLQ
          |
        Worker
          |
        Jira

Pipeline events --> Elasticsearch --> Kibana
API/Worker --------> OpenTelemetry --> OTLP Collector
```

The API handles ingestion and validation. Jira processing is asynchronous and durable. PostgreSQL provides idempotency, queue persistence and dead-letter handling.
