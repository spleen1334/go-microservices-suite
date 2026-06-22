# Mail Service

## Purpose

`mail-service` accepts mail requests and sends messages via SMTP.

## Port and Endpoints

Service listens on port `80`.

Endpoints:
- `POST /send` - send email
- `GET /ping` - heartbeat middleware route

## Request Shape

`POST /send` JSON:
- `from`
- `to`
- `subject`
- `message`

## Dependencies

Configured through environment variables:
- `MAIL_DOMAIN`
- `MAIL_HOST`
- `MAIL_PORT`
- `MAIL_ENCRYPTION`
- `MAIL_USERNAME`
- `MAIL_PASSWORD`
- `FROM_NAME`
- `FROM_ADDRESS`

Local dev uses MailHog (`MAIL_HOST=mailhog`, SMTP `1025`).

## Inbound Integration

- Called by broker service:
  - `POST http://mailer-service/send`

## Templates

Email body templates are in `templates/`:
- `mail.html.gohtml`
- `mail.plain.gohtml`
