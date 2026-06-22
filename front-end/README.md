# Front-End Service

## Purpose

`front-end` is a lightweight UI used to manually test microservice workflows from a browser.

## Port and Behavior

- Runs HTTP server on port `80`
- Serves a single page with buttons for test actions:
  - broker ping
  - authentication flow
  - logging flow
  - email flow
  - gRPC logging flow

## Integration

Browser JavaScript sends requests directly to broker host port:
- `http://localhost:8080`
- `http://localhost:8080/handle`
- `http://localhost:8080/log-grpc`

The page shows sent payload and received response for easy debugging.

## Notes

- Front-end is a test harness, not a production UI.
- It is started locally through `project/Makefile` target `make start`.
