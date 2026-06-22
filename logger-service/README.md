# Logger Service

## Purpose

`logger-service` is the centralized log writer. It stores log events in MongoDB and exposes three ingestion protocols.

## Ports and Endpoints

Service endpoints:
- HTTP on `80`
  - `POST /log`
  - `GET /ping`
- RPC on `5001`
  - method: `RPCServer.LogInfo`
- gRPC on `50001`
  - service: `LogService.WriteLog`

## Dependencies

- MongoDB (`mongo` service)
- Credentials in code: username `admin`, password `password`
- Database: `logs`, collection: `logs`

## Inbound Integration

Receives logs from:
- `broker-service` via RPC and gRPC
- `authentication-service` via HTTP
- `listener-service` via HTTP (forwarded from RabbitMQ events)

## Why Multiple Interfaces

This service demonstrates protocol alternatives for service-to-service communication:
- HTTP for straightforward interoperability
- RPC for simple Go-to-Go internal calls
- gRPC for strongly-typed contract and high-performance transport
