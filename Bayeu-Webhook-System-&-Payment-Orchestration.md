# Bayeu Webhook System & Payment Orchestration

This document outlines the architectural plan for evolving the **Bayeu** repository into a centralized, open-source payment service capable of serving multiple applications (such as Kuala API, e-Imunisasi, etc.).

## Architecture Design

To act as a central payment service, Bayeu needs to:
1. Accept payment initialization requests from client services (like Kuala API) and receive a `callback_url`.
2. Provide a `/status` endpoint so clients can poll or query the current payment and transaction state.
3. Handle payment gateway webhooks (Stripe/Midtrans), update its internal DB, and subsequently forward the event to the client service via the `callback_url`.
4. Sign the forwarded webhook payload using a shared secret (HMAC-SHA256) so the client service can verify the payload's authenticity.

### Sequence Diagram: Payment Initialization & Webhook Flow

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant KualaAPI as Kuala API (Client)
    participant Bayeu as Bayeu (Payment Service)
    participant Gateway as Stripe / Midtrans

    %% Initialization
    User->>KualaAPI: POST /invoices/{id}/pay
    KualaAPI->>Bayeu: POST /initiate-payment <br/> { amount, currency, callback_url }
    Note right of Bayeu: Insert Order (status: none)<br/>Save callback_url
    Bayeu->>Gateway: Create Intent / Snap
    Gateway-->>Bayeu: token / client_secret
    Bayeu-->>KualaAPI: gateway_response
    KualaAPI-->>User: Redirect URL / Token

    %% Payment Execution & Webhook
    User->>Gateway: Completes Payment
    Gateway->>Bayeu: Webhook (payment_intent.succeeded)
    Note right of Bayeu: Verify Signature<br/>Update DB (status: paid, success)
    Note right of Bayeu: Generate HMAC signature<br/>using BAYEU_SHARED_SECRET
    Bayeu->>KualaAPI: POST {callback_url} <br/> Headers: { x-bayeu-signature }<br/> { order_id, payment_status, transaction_status }
    KualaAPI->>KualaAPI: Verify HMAC signature
    KualaAPI->>KualaAPI: Update Kill Bill<br/>(Create External Payment)
    KualaAPI-->>Bayeu: 200 OK
    Bayeu-->>Gateway: 200 OK
```

### Sequence Diagram: Check Status Flow

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant KualaAPI as Kuala API (Client)
    participant Bayeu as Bayeu (Payment Service)

    User->>KualaAPI: GET /invoices/{id}/status
    KualaAPI->>Bayeu: GET /status/{order_id}
    Note right of Bayeu: Fetch payments & transactions status
    Bayeu-->>KualaAPI: { payment_status, transaction_status }
    KualaAPI-->>User: Status response
```

## Proposed Changes

### 1. Bayeu Repository

#### Database Migrations
- **Add Callback URL**: Create a migration `20260612150000_alter_status_enum_invoice_pay.sql` to:
  - Add `callback_url` (VARCHAR) to the `orders` table.
  - Add `started` to `transactions_status_enum`.
  - Add `unpaid` to `payments_status_enum`.
  - Add `none` to `orders_status_enum`.

#### New Endpoints
- **`POST /initiate-payment`**: 
  - Accepts `amount`, `currency`, `gateway`, `user_id`, and `callback_url`.
  - Creates an `orders` record (status: 'none') holding the `callback_url`.
  - Returns the gateway intent token/URL.
- **`GET /status/:order_id`**: 
  - Queries the DB for the specified `order_id`.
  - Returns the associated `order`, `payment`, and `transaction` statuses.

#### Webhook Forwarding
- **Forwarding Service**: After Bayeu processes a Stripe/Midtrans webhook and updates its DB (to `paid`/`success`), it retrieves the `callback_url` from the associated `order`.
- **HMAC Signature Generation**: Bayeu will stringify the payload and sign it using HMAC-SHA256 with a `BAYEU_SHARED_SECRET` environment variable.
- Bayeu makes a `POST` request to the `callback_url` with the signed payload in the headers (e.g., `x-bayeu-signature`) and a standardized body indicating the updated status.

### 2. Kuala API Repository

#### API Endpoints
- **`POST /invoices/{invoiceId}/pay`**: 
  - Fetches the invoice from Kill Bill `GET /1.0/kb/invoices/{invoiceId}`.
  - Calls Bayeu `POST /initiate-payment` providing the callback URL `https://<KUALA_API_HOST>/invoices/bayeu-webhook`.
  - Returns the payment URL to the client.
- **`POST /invoices/bayeu-webhook`**: 
  - Receives the webhook from Bayeu.
  - Computes the HMAC-SHA256 signature using its copy of the `BAYEU_SHARED_SECRET`.
  - Validates the `x-bayeu-signature` header against the computed signature.
  - If valid and successful, registers the payment in Kill Bill via `POST /1.0/kb/invoices/{invoiceId}/payments` with `externalPayment=true`.

## Verification Plan

### Automated Tests
- Write unit tests for `kuala-api`'s new handlers (`pay.ts` and `webhook.ts`), mocking the Bayeu API calls and testing the HMAC signature validation logic.
- Run `deno test` to verify logic and coverage.

### Manual Verification
- Deploy Bayeu migrations locally.
- Run both Bayeu and Kuala Edge Functions locally.
- Send a request to `kuala-api` `POST /invoices/{invoiceId}/pay` and verify that the DB records are successfully created in Bayeu (`orders`, `payments`, `transactions`).
- Trigger a mock Stripe webhook event to Bayeu, and verify that Bayeu successfully forwards the signed payload to Kuala API, which in turn updates Kill Bill.
