# Operations

## Database migrations

Run Alembic as a controlled deployment step:

```bash
alembic upgrade head
```

Do not execute migrations independently from every API/worker replica.

## Kubernetes

PostgreSQL runs as a StatefulSet with persistent storage through `volumeClaimTemplates`. The API and worker are separate deployments.
