# Microservices Learning Project (Golang)

This folder is the orchestration root for a Go microservices learning system.

The project demonstrates:
- API gateway style routing through a broker service
- synchronous service-to-service calls over HTTP
- asynchronous messaging with RabbitMQ topics
- RPC and gRPC communication patterns
- per-service data ownership (PostgreSQL for auth, MongoDB for logs)

## Repository Structure

From the repo root (`microservices`):
- `front-end` - test UI that triggers workflows
- `broker-service` - central request router/orchestrator
- `authentication-service` - credential validation against PostgreSQL
- `logger-service` - writes logs into MongoDB (HTTP, RPC, gRPC interfaces)
- `mail-service` - sends email through SMTP (MailHog in local dev)
- `listener-service` - RabbitMQ consumer that forwards events to logger
- `project` (this folder) - docker compose, Makefile, swarm/k8s manifests, Caddy config

## Tech Stack and Important Libraries

Core technologies:
- Go 1.18 (all services)
- Docker and Docker Compose (local orchestration from this folder)
- Caddy (reverse proxy setup in `project/Caddyfile`)
- RabbitMQ (async messaging)
- PostgreSQL (authentication data)
- MongoDB (log data)
- MailHog (local SMTP testing)
- Kubernetes and Docker Swarm manifests (deployment learning examples)

Important Go libraries used across services:
- `github.com/go-chi/chi/v5` - HTTP router for broker, auth, logger, mail services
- `github.com/go-chi/cors` - CORS middleware on HTTP services
- `github.com/rabbitmq/amqp091-go` - RabbitMQ producer/consumer integration
- `google.golang.org/grpc` + `google.golang.org/protobuf` - gRPC communication and generated contracts
- `net/rpc` (stdlib) - RPC integration between broker and logger
- `go.mongodb.org/mongo-driver` - MongoDB integration in logger service
- `github.com/jackc/pgx/v4` and `github.com/jackc/pgconn` - PostgreSQL driver stack in authentication service
- `golang.org/x/crypto/bcrypt` - password hash comparison in authentication
- `github.com/xhit/go-simple-mail/v2` - SMTP mail sending in mail service
- `github.com/vanng822/go-premailer` - CSS inlining for HTML emails

## Main Entry Point

The main entry point for running the system is this folder and its `Makefile`.

Important targets:
- `make up` - starts containers with existing images/binaries
- `make up_build` - builds service binaries, rebuilds images, starts containers
- `make down` - stops containers
- `make start` - builds and runs `front-end` binary locally
- `make stop` - stops local `front-end` process

Build targets used by `up_build` compile Linux binaries for container images:
- `build_broker`, `build_auth`, `build_logger`, `build_mail`, `build_listener`

## How Services Are Connected

High-level flow:

```text
Front-end UI
   |
   | HTTP (localhost:8080)
   v
Broker Service
   |-- HTTP --> Authentication Service --> PostgreSQL
   |-- HTTP --> Mail Service -----------> SMTP (MailHog)
   |-- RPC ----> Logger Service --------> MongoDB
   |-- gRPC ---> Logger Service --------> MongoDB
   |-- AMQP ---> RabbitMQ topic exchange (optional path)
                        |
                        v
                 Listener Service
                        |
                        v
                 HTTP --> Logger Service --> MongoDB
```

## Local Run (Typical)

1. Start infrastructure and backend services:
   - `cd project`
   - `make up_build`
2. Start UI service from same Makefile:
   - `make start`
3. Open the app:
   - front-end: `http://localhost`
   - broker health path is available on container side (`/ping`), broker mapped to host `:8080`
   - MailHog UI: `http://localhost:8025`

## Important Integration Points

- Docker service names are part of integration contracts:
  - `broker-service`, `authentication-service`, `logger-service`, `mailer-service`, `rabbitmq`, `mongo`, `postgres`, `mailhog`
- `authentication-service` expects `DSN` environment variable for Postgres.
- `mail-service` expects SMTP/env settings (`MAIL_HOST`, `MAIL_PORT`, `FROM_ADDRESS`, etc.).
- `logger-service` exposes multiple interfaces:
  - HTTP on `80`
  - RPC on `5001`
  - gRPC on `50001`
- Broker action routing contract (`POST /handle`):
  - `action: "auth"`, `action: "log"`, `action: "mail"`

## Known Caveats in Current Code

- In `authentication-service/cmd/api/main.go`, repository setup is defined but not called (`app.setupRepo(conn)`), which can break auth unless fixed.
- RabbitMQ publish/consume exchange names are inconsistent:
  - consumer binds `logs_topic`
  - emitter publishes to `log_topics`
  - if using RabbitMQ logging path, these names must match.
- Front-end JavaScript currently posts directly to `http://localhost:8080`, so broker must be reachable on that host port.

## Why This Project Is Useful for Learning

This project is intentionally practical: you can compare multiple communication patterns (HTTP vs RPC vs gRPC vs message broker), see service boundaries in separate repos, and debug end-to-end behavior with real infrastructure dependencies.
