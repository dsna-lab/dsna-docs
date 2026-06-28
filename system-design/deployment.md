# Deployment Design

## Local Workspace Layout

The local Docker Compose configuration expects sibling repositories:

```text
workspace/
|-- dsna-infra/
|   `-- docker-compose.yml
|-- dsna-core-service/
|   `-- Dockerfile
|-- dsna-visualization-service/
|   `-- Dockerfile
`-- dsna-web-app/
    |-- Dockerfile
    `-- nginx.conf
```

Run Docker Compose from `dsna-infra`. Build contexts resolve to the sibling
service repositories.

## Local Containers

| Container | Internal port | Host port | Purpose |
| --- | ---: | ---: | --- |
| `web-app` | 80 | 3000 | Angular static files and reverse proxy |
| `core-service` | 8080 | 8080 | Authentication, profiles, persistence |
| `visualization-service` | 8081 | 8081 | Visualization operations |
| `postgres-db` | 5432 | 5432 | Local PostgreSQL database |

All containers join the `dsna-network` bridge network. Service-to-service
traffic uses Compose DNS names rather than `localhost`.

## Routing

nginx serves the Angular application and routes:

- `/login`, `/register`, `/logout`, and `/api/*` to `core-service:8080`.
- `/vis-api/*` to `visualization-service:8081/api/*`.
- All other paths to Angular's `index.html` for client-side routing.

## Database Initialization

PostgreSQL initializes the `dsa_lab` schema from SQL scripts in the core service
repository when its named volume is first created. Initialization scripts do
not rerun for an existing volume.

## Production Considerations

Before production deployment:

- Store database credentials and application secrets in a secret manager.
- Do not publish database or internal service ports unless operationally
  required.
- Add TLS termination and trusted proxy configuration.
- Add container health checks for all application services.
- Use immutable image tags and a container registry.
- Replace local named volumes with managed durable storage.
- Add centralized logs, metrics, traces, and alerting.
