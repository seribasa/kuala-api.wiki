# Invoice Payment Orchestration

This document outlines the plan to orchestrate invoice payments using Kill Bill and the Bayeu open-source payment repository.

## User Review Required

> [!IMPORTANT]
> Please review the "Open Questions" section below before approving this plan. The interaction between Bayeu's webhooks and Kill Bill's payment states requires clarification to ensure the correct architecture.

## Open Questions

> [!WARNING]
> 1. **Bayeu flow update**: Currently, Bayeu's `POST /initiate` only creates an `order` (status: 'draft') and lets the webhook handle inserting the `payments` and `transactions` (when `payment_intent.created` fires). For the new `/invoice-pay` endpoint, should it directly insert into `payments` (status: 'unpaid') and `transactions` (status: 'started') *before* calling the gateway, or should we continue relying on webhooks to insert them but with the new statuses?
> 2. **Kill Bill Payment Timing**: The spec says "Creates a payment for the invoice in Kill Bill". Because Bayeu is an external gateway that requires a user redirect/action (e.g., Stripe Checkout / Midtrans Snap), the payment won't be completed immediately. Should `kuala-api` trigger an "external payment" in Kill Bill with a "PENDING" state immediately inside the `/pay` endpoint, or should it wait for Bayeu's webhook to hit `kuala-api` and then update Kill Bill to "SUCCESS"? 
> 3. **Bayeu Endpoint Payload**: The new Bayeu endpoint `POST /invoice-pay` will take the `amount`, `currency`, `gateway` (stripe/midtrans), `user_id`, `customer_name`, and `customer_email`. Is there any additional information you'd like to pass to Bayeu (like `invoice_id` explicitly linked to the order)?

## Proposed Changes

### Bayeu Repository

#### [NEW] supabase/migrations/20260612150000_alter_status_enum_invoice_pay.sql
- Create a migration to append the requested ENUM values:
  - `ALTER TYPE transactions_status_enum ADD VALUE 'started';`
  - `ALTER TYPE payments_status_enum ADD VALUE 'unpaid';`
  - `ALTER TYPE orders_status_enum ADD VALUE 'none';`

#### [NEW] supabase/functions/payments/handlers/invoicePay.ts
- Create a new endpoint handler `handleInvoicePay` that bypasses product validation (as the amount is strictly supplied by Kill Bill's invoice).
- Extract user info from JWT header.
- Insert an `orders` record with `status: 'none'`.
- Depending on the answer to Open Question 1, either insert `payments` and `transactions` manually or defer to webhook.
- Create Intent via Stripe/Midtrans.
- Update `orders` gateway response and return.

#### [MODIFY] supabase/functions/payments/index.ts
- Register the new route: `app.post("/invoice-pay", handleInvoicePay);`

---

### Kuala API Repository

#### [NEW] supabase/functions/kuala/handlers/invoices/pay.ts
- Implement the `POST /invoices/{invoiceId}/pay` endpoint.
- Ensure the user is authorized.
- Fetch the invoice details from Kill Bill `GET /1.0/kb/invoices/{invoiceId}` to determine `amount` and `currency`.
- Invoke the newly created Bayeu `POST /payments/invoice-pay` endpoint, passing in the user context and invoice data.
- Trigger Kill Bill's `POST /1.0/kb/invoices/{invoiceId}/payments` with `externalPayment=true` (handling state based on Open Question 2).
- Return the Bayeu gateway response (e.g., Stripe Client Secret or Midtrans Redirect URL) to the user.

#### [MODIFY] supabase/functions/kuala/index.ts
- Mount the new `/invoices/:invoiceId/pay` handler to the hono router.

## Verification Plan

### Automated Tests
- Write unit tests for `kuala-api`'s new handler mocking Kill Bill and Bayeu fetch calls.
- Run `deno test` to verify `pay.ts` logic.

### Manual Verification
- Deploy Bayeu migrations locally.
- Run both Bayeu and Kuala Edge Functions locally.
- Send a request to `kuala-api` `POST /invoices/{invoiceId}/pay` and verify that the DB records are successfully created in Bayeu (`orders`, `payments`, `transactions`) and that Kill Bill has the payment registered correctly.


### Note
- Buat sistem webhook di `bayeu` sehingga sistem lain (example: kuala-api) bisa mudah regis callback ke bayeu
- Buat satu endpoint `/status` di `bayeu` untuk ngecek status `payment` dan `transaction` di `DB bayeu`
