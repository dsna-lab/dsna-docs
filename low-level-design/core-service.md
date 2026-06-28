# Core Service Low-Level Design

## Responsibility

The core service owns durable application data and security-sensitive user
operations. It is a Java 21 Spring Boot application listening on port `8080`.

## Current Layers

| Layer | Current types |
| --- | --- |
| Controllers | `AuthController`, `ProfileController` |
| Services | `UserService`, `ProfileService`, `UserDetailsServiceImpl` |
| Repositories | `UserRepository`, `ProfileRepository` |
| Entities | `User`, `Profile` |
| Security | `SecurityConfig`, BCrypt password encoding, form login sessions |

JWT authentication, workspace APIs, and Kafka consumers described in the
initial LLD are planned rather than current behavior.

## Current Database Schema

Schema: `dsa_lab`

### `user_account`

| Column | Type | Constraints |
| --- | --- | --- |
| `id` | `SERIAL` | Primary key |
| `username` | `VARCHAR(255)` | Unique, not null |
| `password` | `VARCHAR(255)` | Not null |
| `email` | `VARCHAR(255)` | Unique, not null |
| `registration_date` | `TIMESTAMP` | Defaults to current timestamp |

### `user_profile`

| Column | Type | Constraints |
| --- | --- | --- |
| `id` | `SERIAL` | Primary key |
| `user_id` | `INTEGER` | Unique FK to `user_account.id` |
| `first_name` | `VARCHAR(255)` | Optional |
| `last_name` | `VARCHAR(255)` | Optional |
| `date_of_birth` | `DATE` | Optional |
| `bio` | `TEXT` | Optional |
| `created_at` | `TIMESTAMP` | Defaults to current timestamp |
| `updated_at` | `TIMESTAMP` | Defaults to current timestamp |

## Planned Persistence

The target design adds saved workspaces and execution history. A saved
workspace records its owner, algorithm type, initial state, and creation time.
The final schema and migration strategy should be defined before implementation.

## Security

The current implementation uses Spring Security form login, HTTP sessions, and
BCrypt password hashes. Registration is public; profile routes require an
authenticated session. Production configuration must restore CSRF protection
or use a suitable token-based alternative.

## Configuration

Docker supplies the datasource URL, username, and password through Spring
environment variables. The service connects to `postgres-db` over the Compose
network.
