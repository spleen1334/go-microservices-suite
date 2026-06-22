# Broker Service

## Purpose

`broker-service` is the orchestration entry point for backend actions. It receives a single request shape and routes work to the appropriate service.

## Port and Endpoints

Service listens on port `80` (mapped to host `8080` in compose).

Endpoints:
- `POST /` - simple broker test response
- `POST /handle` - action router (`auth`, `log`, `mail`)
- `POST /log-grpc` - explicit gRPC log path
- `GET /ping` - heartbeat middleware route

## Request Contract (`/handle`)

Payload:
- `action: "auth"` with `auth` object (`email`, `password`)
- `action: "log"` with `log` object (`name`, `data`)
- `action: "mail"` with `mail` object (`from`, `to`, `subject`, `message`)

## Downstream Connections

- Auth: HTTP `POST http://authentication-service/authenticate`
- Mail: HTTP `POST http://mailer-service/send`
- Logger (default `/handle` log path): RPC `logger-service:5001`
- Logger (gRPC path): gRPC `logger-service:50001`
- RabbitMQ (optional function): AMQP publish to exchange path

## Integration Notes

- This service depends on RabbitMQ startup (`amqp://guest:guest@rabbitmq`).
- Broker retries RabbitMQ connection with exponential backoff.
- If enabling AMQP log flow, ensure exchange naming matches listener (`logs_topic`).
