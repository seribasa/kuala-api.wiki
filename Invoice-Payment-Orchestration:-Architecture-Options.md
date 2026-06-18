# Invoice Payment Orchestration: Architecture Options

This document outlines two architectural plans for evolving the **Bayeu** repository into a centralized payment service. 
Option A represents the previously discussed "Lightweight" approach, while Option B introduces a "High-Tech Event-Driven" system.

## User Review Required

> [!IMPORTANT]
> Please review the comparison table at the bottom and the sequence diagrams for both options. Let me know which architecture you prefer to move forward with. Option B represents a much more robust, enterprise-grade payment service design.

---

## Option A: Lightweight Dynamic Webhooks

This approach focuses on simplicity. The client dynamically passes the `callback_url` when creating a payment, and Bayeu directly forwards the gateway webhooks to that URL via synchronous HTTP requests.

### Sequence Diagram
```mermaid
sequenceDiagram
    autonumber
    actor User
    participant KualaAPI as Kuala API (Client)
    participant Bayeu as Bayeu (Payment Service)
    participant Gateway as Stripe / Midtrans

    User->>KualaAPI: POST /invoices/{id}/pay
    KualaAPI->>Bayeu: POST /initiate-payment <br/> { amount, currency, callback_url }
    Note right of Bayeu: Insert Order<br/>Save callback_url
    Bayeu->>Gateway: Create Intent / Snap
    Gateway-->>Bayeu: token / client_secret
    Bayeu-->>KualaAPI: gateway_response
    KualaAPI-->>User: Redirect URL / Token

    User->>Gateway: Completes Payment
    Gateway->>Bayeu: Webhook (payment_intent.succeeded)
    Note right of Bayeu: Verify Signature & Update DB
    Note right of Bayeu: Generate HMAC signature
    Bayeu->>KualaAPI: POST {callback_url} <br/> Headers: { x-bayeu-signature }
    KualaAPI->>KualaAPI: Verify HMAC signature & Update Kill Bill
    KualaAPI-->>Bayeu: 200 OK
    Bayeu-->>Gateway: 200 OK
```

---

## Option B: High-Tech Event-Driven Webhook Management

This approach introduces an event-driven webhook architecture inside Bayeu using a Message Broker (like RabbitMQ, which Kuala API already utilizes). 
Instead of dynamically passing URLs, clients pre-register their webhooks. Bayeu publishes events internally and a dedicated dispatcher handles reliable delivery to clients.

### Architecture Features
1. **Webhook Management API**: Clients register their webhook URLs (and a shared secret) via a CRUD API in Bayeu (`POST /webhooks`). 
2. **Event Publisher**: When Bayeu receives a webhook from Stripe/Midtrans, it updates its DB and publishes a domain event (e.g., `payment.success`) to the Event Bus (RabbitMQ).
3. **Webhook Dispatcher (Worker)**: A background worker consumes the event, fetches the registered webhooks for the client, and dispatches the HTTP POST request. It includes automatic retries (with Dead Letter Queues) for failed deliveries.
4. **Webhook Logs**: Bayeu maintains a `webhook_deliveries` table to track the status, payload, and response of every dispatched webhook for observability.

### Sequence Diagram
```mermaid
sequenceDiagram
    autonumber
    actor User
    participant KualaAPI as Kuala API (Client)
    participant BayeuAPI as Bayeu API
    participant Broker as RabbitMQ (Event Bus)
    participant Dispatcher as Bayeu Dispatcher
    participant Gateway as Stripe / Midtrans

    %% Pre-requisite
    KualaAPI->>BayeuAPI: POST /webhooks (Register URL & Secret)
    Note right of BayeuAPI: Save to `webhooks` table

    %% Initialization
    User->>KualaAPI: POST /invoices/{id}/pay
    KualaAPI->>BayeuAPI: POST /initiate-payment <br/> { amount, currency, service_id }
    BayeuAPI->>Gateway: Create Intent / Snap
    BayeuAPI-->>KualaAPI: gateway_response
    KualaAPI-->>User: Redirect URL / Token

    %% Payment Execution & Webhook
    User->>Gateway: Completes Payment
    Gateway->>BayeuAPI: Webhook (payment_intent.succeeded)
    Note right of BayeuAPI: Update DB (status: paid)
    BayeuAPI->>Broker: Publish Event: `payment.success`
    BayeuAPI-->>Gateway: 200 OK

    %% Dispatcher
    Broker->>Dispatcher: Consume `payment.success`
    Note right of Dispatcher: Fetch registered webhooks<br/>Create `webhook_deliveries` record
    Dispatcher->>KualaAPI: POST {registered_url} <br/> Headers: { x-bayeu-signature }
    KualaAPI->>KualaAPI: Verify HMAC signature<br/>Update Kill Bill
    KualaAPI-->>Dispatcher: 200 OK
    Note right of Dispatcher: Update `webhook_deliveries` status to success
```

### Proposed Changes for Option B

#### Bayeu Repository
- **Migrations**:
  - `webhooks` table: `id`, `service_id`, `url`, `secret`, `event_types`, `created_at`.
  - `webhook_deliveries` table: `id`, `webhook_id`, `payload`, `response_status`, `created_at`.
- **New Endpoints**:
  - `POST /webhooks` (Register a new webhook)
  - `GET /webhooks` (List registered webhooks)
  - `GET /webhooks/deliveries` (List delivery logs)
  - `GET /status/:order_id` (Check payment status directly)
- **Infrastructure**: Set up a RabbitMQ connection in Bayeu.
- **Background Worker**: Create a Deno script/worker in Bayeu to consume RabbitMQ messages and dispatch them to the `webhooks.url` endpoints.

#### Kuala API Repository
- Kuala API calls `POST /webhooks` during deployment/startup to ensure its callback URL is registered.
- `POST /invoices/{invoiceId}/pay` calls Bayeu's initiate passing a `service_id` (e.g., `kuala-api`) instead of a dynamic URL.

---

## Comparison Summary

| Feature | Option A (Lightweight) | Option B (Event-Driven Management) |
| :--- | :--- | :--- |
| **Complexity** | Low. Easy to implement immediately. | High. Requires RabbitMQ and background workers in Bayeu. |
| **Reliability** | Relies entirely on Stripe/Midtrans retry mechanism. If Bayeu's forward request to Kuala fails, the event might be lost. | Extremely high. The broker ensures the event is never lost, and the internal dispatcher handles retries cleanly. |
| **Scalability** | Good for single/few clients. | Excellent for a central payment service heavily utilized by multiple apps. |
| **Observability** | Only visible via Gateway dashboards. | Dedicated `webhook_deliveries` table for tracking failed/successful webhooks across all internal clients. |
| **Registration** | Passed dynamically per payment. | Pre-registered via API per service. |
