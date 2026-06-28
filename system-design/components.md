# System Components

## DSNA Web App

The Angular application is the user-facing workspace. It is responsible for:

- Rendering arrays, nodes, graphs, and algorithm state.
- Providing playback controls such as play, pause, step, and reset.
- Managing authentication and profile workflows.
- Calling the visualization and core APIs through the nginx reverse proxy.

The current application uses Angular services and route-based pages. Rich
playback state management with Signals or NgRx is planned.

## DSNA Visualization Service

The visualization service owns transient algorithm state and visualization
operations. It is intended to:

- Execute supported algorithms in memory.
- Produce ordered visualization frames.
- Expose REST endpoints for simple operations.
- Stream frames through WebSockets or server-sent events in a later phase.
- Publish execution-completed events when Kafka integration is introduced.

This service should remain independent of PostgreSQL unless a durable
visualization requirement is introduced.

## DSNA Core Service

The core service is the persistence boundary. It owns:

- User registration and authentication.
- User profile management.
- Saved workspace persistence.
- Execution history persistence when asynchronous events are added.

It is the only application service that connects directly to PostgreSQL.

## PostgreSQL

PostgreSQL stores durable user and workspace data. The current implementation
contains `user_account` and `user_profile` tables under the `dsa_lab` schema.
Saved workspaces and execution history are planned additions.

## Kafka

Kafka is optional in the initial architecture. Its planned role is to decouple
long-running algorithm jobs and execution analytics from synchronous requests.
It is not required for the current local Docker stack.

## Primary Flows

### Authentication

1. The browser sends the request through nginx.
2. nginx proxies authentication and profile routes to the core service.
3. The core service validates credentials and reads or writes PostgreSQL.
4. The response and session cookie return through nginx.

### Visualization

1. The browser sends visualization requests through `/vis-api`.
2. nginx removes the `/vis-api` prefix and proxies to the visualization
   service `/api` routes.
3. The visualization service updates in-memory state and returns the next
   representation.
4. Planned WebSocket support will stream ordered frames for playback.

### Saved Workspace

The planned flow sends workspace CRUD requests from the web app through the
gateway layer to the core service and PostgreSQL.
