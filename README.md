# DSNA Architecture

Architecture and design documentation for the DSNA data-structures and
algorithms visualization platform.

## System Overview

DSNA is split into three application services:

- **DSNA Web App** - Angular user interface for authentication, workspace
  controls, and algorithm visualization.
- **DSNA Visualization Service** - Spring Boot service for in-memory algorithm
  execution and visualization state.
- **DSNA Core Service** - Spring Boot service for users, profiles, saved
  workspaces, and PostgreSQL persistence.

Kafka-based execution events and real-time WebSocket streaming are planned
extensions. The current implementation should be checked before treating these
interfaces as production contracts.

## Technology Stack

| Area | Technology |
| --- | --- |
| Web client | Angular 19, TypeScript, nginx |
| Services | Java 21, Spring Boot 3 |
| Database | PostgreSQL |
| Local deployment | Docker Compose |
| Planned asynchronous messaging | Apache Kafka |

## Documentation

- [System components](system-design/components.md)
- [Deployment design](system-design/deployment.md)
- [Core service design](low-level-design/core-service.md)
- [Visualization service design](low-level-design/visualization-service.md)
- [Web application design](low-level-design/web-app.md)
- [Editable architecture diagram](diagrams/hld-overview.mmd)
- [Rendered architecture overview](system-design/diagrams/hld-overview.png)

## Repositories

- [dsna-core-service](https://github.com/dsna-lab/dsna-core-service)
- [dsna-visualization-service](https://github.com/dsna-lab/dsna-visualization-service)
- [dsna-web-app](https://github.com/dsna-lab/dsna-web-app)
- [dsna-infra](https://github.com/dsna-lab/dsna-infra)

## Document Status

These documents consolidate the initial HLD and LLD notes. Planned contracts
are identified explicitly and should evolve alongside implementation changes.
