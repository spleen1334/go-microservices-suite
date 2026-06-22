# Listener Service

## Purpose

`listener-service` consumes RabbitMQ topic messages and forwards them to `logger-service` over HTTP.

## Runtime Behavior

- Connects to RabbitMQ (`amqp://guest:guest@rabbitmq`)
- Declares/binds to topic exchange `logs_topic`
- Subscribes to routing keys:
  - `log.INFO`
  - `log.WARNING`
  - `log.ERROR`

## Outbound Integration

For each consumed payload, posts to:
- `POST http://logger-service/log`

Payload format:
- `name`
- `data`

## Learning Value

This service demonstrates asynchronous event-driven integration and decoupling from request/response flows.
