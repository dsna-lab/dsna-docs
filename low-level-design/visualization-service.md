# Visualization Service Low-Level Design

## Responsibility

The visualization service owns transient data-structure state and algorithm
execution. It is a Java 21 Spring Boot application listening on port `8081`.

## Current API

The current array API is rooted at `/api/v1/arrays`:

| Method | Path | Operation |
| --- | --- | --- |
| `POST` | `/api/v1/arrays` | Create array state |
| `GET` | `/api/v1/arrays` | Read array state |
| `PUT` | `/api/v1/arrays/{index}` | Update one element |
| `DELETE` | `/api/v1/arrays/{index}` | Delete one element |

The service keeps this state in memory and does not require a database.

## Planned Streaming Interface

The target WebSocket endpoint is `/ws/visualize`. A client request is expected
to identify an algorithm and its input:

```json
{
  "algo": "MERGE_SORT",
  "data": [5, 2, 8, 1, 9]
}
```

The service will emit ordered frames:

```json
{
  "step": 1,
  "comparing": [0, 1],
  "swapped": false,
  "arrayState": [5, 2, 8, 1, 9]
}
```

Before implementation, the protocol should also define:

- Execution and frame identifiers.
- Completion and failure messages.
- Backpressure, cancellation, and reconnect behavior.
- Validation and maximum input sizes.
- Compatibility/version fields.

## Core Service Interaction

`CORE_SERVICE_URL` is reserved for calls to the core service over the Docker
network. Current array operations do not require that dependency. Future
authentication forwarding and workspace persistence should use this configured
base URL rather than a hard-coded host.

## Planned Kafka Events

An `Execution_Completed` event may be published for history and analytics.
Event naming, schema versioning, retries, idempotency, and dead-letter handling
must be specified before Kafka becomes part of the required deployment.
