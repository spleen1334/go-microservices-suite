# Go Microservices Suite — Learning Project

This repository is a personal Go/Golang learning project for building and wiring a small distributed system. It demonstrates service boundaries, HTTP calls, RabbitMQ messaging, RPC, gRPC, database ownership, Docker Compose, Swarm, and Kubernetes manifests. It is not production software.

## Learning Goals

- Practice decomposing a web application into multiple Go services.
- Compare synchronous HTTP calls with RPC, gRPC, and asynchronous RabbitMQ events.
- Learn per-service persistence with PostgreSQL and MongoDB.
- Understand local orchestration with Docker Compose and deployment-oriented manifests.
- Study the operational complexity introduced by service boundaries.

## Tech Stack

- Go / Golang
- Chi router and CORS middleware
- PostgreSQL for authentication data
- MongoDB for logging data
- RabbitMQ for asynchronous events
- MailHog for local SMTP testing
- gRPC / Protocol Buffers and standard-library RPC
- Docker Compose, Docker Swarm, and Kubernetes manifests

## Application Domain

The system models a simple service-based application where a front-end calls a broker, and the broker routes work to authentication, logging, mail, and messaging services.

## Architecture Overview

```text
Front-end UI
   |
   | HTTP
   v
Broker Service
   |-- HTTP --> Authentication Service --> PostgreSQL
   |-- HTTP --> Mail Service -----------> MailHog/SMTP
   |-- RPC ----> Logger Service --------> MongoDB
   |-- gRPC ---> Logger Service --------> MongoDB
   |-- AMQP ---> RabbitMQ topic exchange
                    |
                    v
              Listener Service
                    |
                    v
              HTTP --> Logger Service --> MongoDB
```

## Project Structure

| Path | Purpose |
| --- | --- |
| `front-end/` | Test UI for triggering service workflows |
| `broker-service/` | Central request router/orchestrator |
| `authentication-service/` | Credential validation against PostgreSQL |
| `logger-service/` | Log persistence through HTTP, RPC, and gRPC interfaces |
| `mail-service/` | Email sending through local SMTP/MailHog |
| `listener-service/` | RabbitMQ consumer that forwards events to logger |
| `project/` | Docker Compose, Makefile, Swarm, Kubernetes, and local orchestration assets |

## Running Locally

Use the orchestration folder:

```bash
cd project
make up_build
make start
```

Useful local endpoints:

- Front-end: `http://localhost`
- Broker service: `http://localhost:8080`
- MailHog UI: `http://localhost:8025`

## Tests

Run tests from each service folder:

```bash
cd broker-service && go test ./...
cd authentication-service && go test ./...
cd logger-service && go test ./...
cd mail-service && go test ./...
cd listener-service && go test ./...
cd front-end && go test ./...
```

Some integration behavior depends on Docker Compose services being available.

## Configuration / Secrets

- Compose, Swarm, and Kubernetes files contain local demo credentials such as `password` and RabbitMQ `guest:guest`.
- These are learning defaults for local containers only.
- Do not reuse these credentials for production or public deployments.
- Keep local generated logs, binaries, IDE files, and service data out of version control.

## Notes For Future Study

- Fix or verify the authentication repository initialization path noted in `project/README.md`.
- Align RabbitMQ exchange naming between producer and consumer before using the AMQP logging path.
- Compare HTTP, RPC, gRPC, and RabbitMQ operational trade-offs.
- Add health checks and configuration validation to services.
- Review Kubernetes manifests for secrets/config separation.

## Git / Remote Publishing

- Intended GitHub repository: `spleen1334/go-microservices-suite`.
- Publish as a learning mono-repo containing multiple Go services.
- Existing uncommitted source changes must be reviewed before publishing.

## Suggested GitHub Topics

- go
- golang
- learning-project
- microservices
- distributed-systems
- docker-compose
- kubernetes
- rabbitmq
- grpc
- rpc
- postgresql
- mongodb
- mailhog
- chi-router

## Status

- Personal learning project.
- Multi-service Go system.
- Not production-ready.
