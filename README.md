# PSPSim

PSPSim is a Spring Boot payment service provider simulator. It exposes an API for creating and retrieving payments, provides a hosted checkout page for paying or failing a test payment, and records/delivers webhook events for payment status changes.

## Features

- Create payments through a secured API (`X-API-KEY` authentication)
- Retrieve payment details by public payment ID
- Idempotent payment creation with `Idempotency-Key` support
- Hosted checkout page at `/checkout/{paymentId}`
- Simulate payment outcomes (pay or mark as failed)
- Payment statuses: `PENDING`, `SUCCEEDED`, `FAILED`, `EXPIRED`, `CANCELED`, `REFUNDED`
- Webhook event types: `payment.succeeded`, `payment.failed`, `payment.expired`, `payment.refunded`
- Scheduled payment expiry processing
- MySQL persistence with Flyway migrations
- Demo merchant/API key seeding on first run (when no users exist)

## Tech Stack

- Java 25
- Spring Boot 4 (Web MVC, Security, Data JPA, Validation, Thymeleaf, Mail)
- MySQL + Flyway
- Maven

## Prerequisites

- Java 25
- MySQL database
- Maven wrapper included (`./mvnw`)

## Configuration

Create a `.env` file in the project root (see `.env.example`) and set the required values:

```env
APP_URL=

# MySql Database configuration
DB_URL=
DB_USERNAME=
DB_PASSWORD=
DB_DIALECT=

# Mailer
MAIL_HOST=
MAIL_PORT=
MAIL_USERNAME=
MAIL_PASSWORD=

ENCRYPTION_MASTER_KEY=
```

Notes:
- `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`, and `DB_DIALECT` are used by `src/main/resources/application.yaml`.
- The app runs on port `8081` by default.
- Flyway is enabled and Hibernate is set to `ddl-auto: validate`.

## Run Locally

```bash
./mvnw spring-boot:run
```
## Demo Seed Data

On startup, if no users exist, the app seeds a demo user/merchant and creates a demo API key. The generated demo API key and webhook secret are printed to the application logs/console. Copy them when shown.

## How to Use

### 1. Create a payment

Send an authenticated request to the API using the `X-API-KEY` header.

```bash
curl -X POST http://localhost:8081/api/payment \
  -H "Content-Type: application/json" \
  -H "X-API-KEY: <your_api_key>" \
  -H "Idempotency-Key: order-123" \
  -d '{
    "amount": 15000,
    "currency": "PHP",
    "successUrl": "https://merchant.example.com/success",
    "cancelUrl": "https://merchant.example.com/cancel",
    "description": "Test order",
    "reference": "ORDER-123",
    "expiresInMinutes": 30
  }'
```

Request fields (`PaymentRequest`):
- `amount` (required, min `1`): payment amount
- `currency` (required): 3-letter currency code (e.g. `PHP`)
- `successUrl` (required): URL
- `cancelUrl` (optional): URL
- `description` (optional)
- `reference` (optional)
- `expiresInMinutes` (optional): must be between `5` and `1440` (default is `30`)

The response includes payment details and a `checkoutUrl` (for example, `http://localhost:8081/checkout/pay_...`).

### 2. Open the checkout page

Open the returned `checkoutUrl` in a browser:

```text
http://localhost:8081/checkout/{paymentPublicId}
```

The checkout page displays the merchant name, amount, reference/description, and a payment form.

### 3. Complete or fail the payment (checkout endpoints)

Submit card details to pay:

```bash
curl -X POST http://localhost:8081/checkout/{paymentPublicId}/pay \
  -H "Content-Type: application/json" \
  -d '{
    "cardNumber": "4111111111111111",
    "expiry": "12/30",
    "cvc": "123"
  }'
```

Mark a payment as failed:

```bash
curl -X POST http://localhost:8081/checkout/{paymentPublicId}/failed
```

### 4. Retrieve a payment

```bash
curl http://localhost:8081/api/payment/{paymentPublicId} \
  -H "X-API-KEY: <your_api_key>"
```

This returns the current payment record, including status, timestamps, and URLs.

## API Endpoints (from controllers)

- `POST /api/payment` - create a payment (requires `X-API-KEY`)
- `GET /api/payment/{id}` - fetch a payment by public ID (requires `X-API-KEY`)
- `GET /checkout/{id}` - checkout page
- `POST /checkout/{id}/pay` - submit checkout payment
- `POST /checkout/{id}/failed` - mark checkout payment as failed
