# Authentication Service

## Purpose

`authentication-service` validates user credentials against PostgreSQL and returns authenticated user data.

## Port and Endpoints

Service listens on port `80` (mapped to host `8081` in compose).

Endpoints:
- `POST /authenticate` - validate email/password
- `GET /ping` - heartbeat middleware route

## Dependencies

- PostgreSQL database (`postgres` service)
- `DSN` environment variable (configured in `project/docker-compose.yml`)

## Data Model

Users are stored in `users` table (`data/users.sql`).
Default seed includes:
- email: `admin@example.com`
- password hash for: `verysecret`

## Outbound Connections

- Sends auth log events via HTTP to logger:
  - `POST http://logger-service/log`

## Important Integration Point

`Config` uses a repository interface for DB operations. Repository initialization method exists (`setupRepo`), and it must be called during startup for auth calls to work correctly.
