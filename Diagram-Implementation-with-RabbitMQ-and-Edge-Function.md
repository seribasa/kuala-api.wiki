``` mermaid
sequenceDiagram
    participant C as Client
    participant K as Kuala API (Edge Function)
    participant R as RabbitMQ
    participant A as Account Service (New Container)
    participant S as Subscription Service (New Container)
    participant I as Invoice Service (New Container)
    participant DB as Supabase DB
    participant KB as Kill Bill

    Note over C,KB: CREATE SUBSCRIPTION FLOW
    C->>K: POST /subscriptions<br/>{planId, authToken}
    
    K->>R: Publish SubscriptionRequested<br/>{<br/>eventId: uuid,<br/>correlationId: uuid,<br/>timestamp: ISO8601,<br/>userId: string,<br/>planId: string,<br/>email: string,<br/>name: string,<br/>metadata: {source: "api"}<br/>}
    
    K->>DB: Insert saga state<br/>{<br/>correlationId: uuid,<br/>status: "in_progress",<br/>currentStep: "subscription_requested",<br/>userId: string,<br/>planId: string<br/>}
    
    K-->>C: 202 Accepted<br/>{subscription_id, correlation_id}

    R->>A: Consume SubscriptionRequested<br/>{<br/>eventId: uuid,<br/>correlationId: uuid,<br/>timestamp: ISO8601,<br/>userId: string,<br/>planId: string,<br/>email: string,<br/>name: string,<br/>metadata: {source: "api"}<br/>}
    
    A->>KB: Check/Create Account<br/>GET /1.0/kb/accounts<br/>?externalKey={userId}
    
    alt Account exists
        KB-->>A: 200 OK<br/>{accountId, name, email}
    else Account not found
        A->>KB: POST /1.0/kb/accounts<br/>{<br/>name: string,<br/>email: string,<br/>externalKey: userId,<br/>currency: "USD"<br/>}
        KB-->>A: 201 Created<br/>{accountId, name, email}
    end
    
    A->>DB: Update saga state<br/>{<br/>currentStep: "account_ready",<br/>accountId: string,<br/>updatedAt: timestamp<br/>}
    
    A->>R: Publish AccountReady<br/>{<br/>eventId: uuid,<br/>correlationId: uuid,<br/>timestamp: ISO8601,<br/>userId: string,<br/>accountId: string,<br/>name: string,<br/>email: string,<br/>currency: string,<br/>planId: string,<br/>metadata: {<br/>  createdNew: boolean<br/>}<br/>}

    R->>S: Consume AccountReady<br/>{<br/>eventId: uuid,<br/>correlationId: uuid,<br/>timestamp: ISO8601,<br/>userId: string,<br/>accountId: string,<br/>name: string,<br/>email: string,<br/>currency: string,<br/>planId: string,<br/>metadata: {<br/>  createdNew: boolean<br/>}<br/>}
    
    S->>KB: Check Existing Subscription<br/>GET /1.0/kb/accounts/{accountId}/subscriptions
    
    alt Subscription exists for plan
        KB-->>S: 200 OK<br/>{subscriptions: [...]}
        S->>S: Use existing subscription
    else No subscription exists
        S->>KB: Create Subscription<br/>POST /1.0/kb/accounts/{accountId}/subscriptions<br/>{<br/>accountId: string,<br/>planName: string,<br/>productName: string,<br/>productCategory: "BASE",<br/>billingPeriod: "MONTHLY"<br/>}
        KB-->>S: 201 Created<br/>{subscriptionId, bundleId}
    end
    
    S->>DB: Update saga state<br/>{<br/>currentStep: "subscription_created",<br/>subscriptionId: string,<br/>bundleId: string,<br/>updatedAt: timestamp<br/>}
    
    S->>R: Publish SubscriptionCreated<br/>{<br/>eventId: uuid,<br/>correlationId: uuid,<br/>timestamp: ISO8601,<br/>userId: string,<br/>accountId: string,<br/>subscriptionId: string,<br/>bundleId: string,<br/>planId: string,<br/>metadata: {}<br/>}

    R->>I: Consume SubscriptionCreated<br/>{<br/>eventId: uuid,<br/>correlationId: uuid,<br/>timestamp: ISO8601,<br/>userId: string,<br/>accountId: string,<br/>subscriptionId: string,<br/>bundleId: string,<br/>planId: string,<br/>metadata: {}<br/>}
    
    I->>KB: Check Existing Invoice<br/>GET /1.0/kb/accounts/{accountId}/invoices<br/>?withItems=true
    
    alt Invoice already exists for current period
        KB-->>I: 200 OK<br/>{invoices: [...]}
        I->>I: Use existing invoice
    else No invoice for current period
        I->>KB: Generate Invoice<br/>POST /1.0/kb/invoices<br/>{<br/>accountId: string,<br/>targetDate: ISO8601,<br/>dryRun: false<br/>}
        KB-->>I: 201 Created<br/>{<br/>invoiceId: string,<br/>invoiceNumber: string,<br/>amount: decimal,<br/>currency: string,<br/>invoiceDate: ISO8601,<br/>targetDate: ISO8601<br/>}
    end
    
    I->>DB: Update saga state<br/>{<br/>currentStep: "invoice_generated",<br/>status: "completed",<br/>invoiceId: string,<br/>updatedAt: timestamp<br/>}
    
    I->>R: Publish InvoiceGenerated<br/>{<br/>eventId: uuid,<br/>correlationId: uuid,<br/>timestamp: ISO8601,<br/>userId: string,<br/>accountId: string,<br/>subscriptionId: string,<br/>invoiceId: string,<br/>metadata: {}<br/>}

    Note over C,KB: STATUS TRACKING FLOW
    C->>K: GET /subscriptions/status/{correlationId}<br/>{authToken}
    
    K->>DB: Query saga state<br/>{correlationId: uuid}
    
    DB-->>K: Return saga data<br/>{<br/>correlationId: uuid,<br/>status: "completed",<br/>currentStep: "invoice_generated",<br/>events: [...],<br/>data: {<br/>  userId: string,<br/>  planId: string,<br/>  accountId: string,<br/>  subscriptionId: string,<br/>  invoiceId: string<br/>}<br/>}
    
    K-->>C: 200 OK<br/>{<br/>correlationId: uuid,<br/>status: "completed",<br/>currentStep: "invoice_generated",<br/>progress: {<br/>  totalSteps: 4,<br/>  completedSteps: 4,<br/>  percentage: 100<br/>},<br/>events: [<br/>  {type: "SubscriptionRequested", timestamp: "..."},<br/>  {type: "AccountReady", timestamp: "..."},<br/>  {type: "SubscriptionCreated", timestamp: "..."},<br/>  {type: "InvoiceGenerated", timestamp: "..."}<br/>],<br/>data: {...}<br/>}

    Note over C,KB: GET SUBSCRIPTION FLOW FOR CURRENT USER
    C->>K: GET /subscriptions<br/>{authToken}
        
    K->>KB: Get Subscription Details<br/>GET /1.0/kb/subscriptions/{subscriptionId}
    
    KB-->>K: Return subscription data<br/>{<br/>subscriptionId: string,<br/>bundleId: string,<br/>accountId: string,<br/>planName: string,<br/>productName: string,<br/>billingPeriod: string,<br/>chargedThroughDate: ISO8601,<br/>billingStartDate: ISO8601,<br/>billingEndDate: ISO8601,<br/>state: "ACTIVE"<br/>}
        
    K-->>C: 200 OK<br/>{<br/>subscription: {<br/>  id: string,<br/>  bundleId: string,<br/>  accountId: string,<br/>  userId: string,<br/>  planName: string,<br/>  productName: string,<br/>  billingPeriod: "MONTHLY",<br/>  state: "ACTIVE",<br/>  billingStartDate: ISO8601,<br/>  billingEndDate: ISO8601,<br/>  chargedThroughDate: ISO8601,<br/>  account: {<br/>    name: string,<br/>    email: string,<br/>    currency: string<br/>  }<br/>}<br/>}

    Note over K,I: All services deployed as Supabase Edge Functions
    Note over R: RabbitMQ handles all event messaging with full event schemas
    Note over DB: Supabase Database stores saga states and user-account mappings
    Note over KB: Kill Bill handles billing operations (accounts, subscriptions, invoices)
```

### With Error Handling
``` mermaid
sequenceDiagram
    participant C as Client
    participant K as Kuala API (Edge Function)
    participant R as RabbitMQ
    participant A as Account Service (New Container)
    participant S as Subscription Service (New Container)
    participant I as Invoice Service (New Container)
    participant DB as Supabase DB
    participant KB as Kill Bill

    Note over C,KB: CREATE SUBSCRIPTION FLOW WITH ERROR HANDLING
    C->>K: POST /subscriptions<br/>{planId, authToken}
    
    alt Valid Request
        K->>R: Publish SubscriptionRequested<br/>{<br/>eventId: uuid,<br/>correlationId: uuid,<br/>timestamp: ISO8601,<br/>userId: string,<br/>planId: string,<br/>email: string,<br/>name: string,<br/>metadata: {source: "api"}<br/>}
        
        K->>DB: Insert saga state<br/>{<br/>correlationId: uuid,<br/>status: "in_progress",<br/>currentStep: "subscription_requested",<br/>userId: string,<br/>planId: string<br/>}
        
        K-->>C: 202 Accepted<br/>{subscription_id, correlation_id}
    else Invalid Plan ID
        K-->>C: 400 Bad Request<br/>{error: "Invalid plan ID"}
    else Unauthorized
        K-->>C: 401 Unauthorized<br/>{error: "Invalid token"}
    else User Already Has Active Subscription
        K-->>C: 409 Conflict<br/>{error: "Active subscription exists"}
    else RabbitMQ Connection Failed
        K->>DB: Insert to event_queue (fallback)<br/>{routing_key: "subscription.requested"}
        K-->>C: 202 Accepted (fallback mode)<br/>{subscription_id, correlation_id}
    else Database Connection Failed
        K-->>C: 503 Service Unavailable<br/>{error: "Database temporarily unavailable"}
    end

    Note over A: ACCOUNT SERVICE ERROR HANDLING
    alt RabbitMQ Available
        R->>A: Consume SubscriptionRequested
    else RabbitMQ Fallback Mode
        A->>DB: Poll event_queue for subscription.requested
        DB-->>A: Return pending events
    end
    
    alt Event Processing Success
        A->>KB: Check/Create Account<br/>GET /1.0/kb/accounts?externalKey={userId}
        
        alt Account exists
            KB-->>A: 200 OK<br/>{accountId, name, email}
        else Account not found
            A->>KB: POST /1.0/kb/accounts<br/>{<br/>name: string,<br/>email: string,<br/>externalKey: userId,<br/>currency: "USD"<br/>}
            alt Account Creation Success
                KB-->>A: 201 Created<br/>{accountId, name, email}
            else Kill Bill Timeout
                A->>DB: Update saga state<br/>{status: "failed", error: "Kill Bill timeout"}
                A->>R: Publish AccountCreationFailed<br/>{error: "Kill Bill timeout"}
            else Kill Bill Validation Error
                A->>DB: Update saga state<br/>{status: "failed", error: "Invalid account data"}
                A->>R: Publish AccountCreationFailed<br/>{error: "Validation failed"}
            else Kill Bill Service Down
                A->>DB: Update saga state<br/>{status: "retrying", retryCount: +1}
                Note over A: Retry after exponential backoff
            end
        end
        
        A->>DB: Update saga state<br/>{currentStep: "account_ready", accountId: string}
        
        alt Database Update Success
            A->>R: Publish AccountReady<br/>{accountId, userId, planId, ...}
        else Database Update Failed
            A->>DB: Log error<br/>{error: "Saga state update failed"}
            Note over A: Retry or send to dead letter queue
        end
        
    else Invalid Event Format
        A->>DB: Update saga state<br/>{status: "failed", error: "Invalid event"}
        A->>R: Publish AccountCreationFailed<br/>{error: "Invalid event format"}
    else Duplicate Event Processing
        A->>A: Check event_id in processed_events table
        Note over A: Skip processing if already processed
    end

    Note over S: SUBSCRIPTION SERVICE ERROR HANDLING
    alt Successful Event Consumption
        R->>S: Consume AccountReady
        
        S->>KB: Check Existing Subscription<br/>GET /1.0/kb/accounts/{accountId}/subscriptions
        
        alt Kill Bill Response Success
            alt Subscription exists for plan
                KB-->>S: 200 OK<br/>{subscriptions: [...]}
                S->>S: Validate subscription state
                alt Active Subscription Found
                    S->>DB: Update saga state<br/>{subscriptionId: existing_id}
                else Subscription Cancelled/Expired
                    S->>KB: Reactivate or Create New Subscription
                end
            else No subscription exists
                S->>KB: Create Subscription<br/>POST /1.0/kb/accounts/{accountId}/subscriptions
                alt Subscription Creation Success
                    KB-->>S: 201 Created<br/>{subscriptionId, bundleId}
                else Plan Not Found in Kill Bill
                    S->>DB: Update saga state<br/>{status: "failed", error: "Plan not found"}
                    S->>R: Publish SubscriptionCreationFailed<br/>{error: "Invalid plan"}
                else Account Not Found in Kill Bill
                    S->>DB: Update saga state<br/>{status: "failed", error: "Account not found"}
                    S->>R: Publish SubscriptionCreationFailed<br/>{error: "Account missing"}
                else Payment Method Required
                    S->>DB: Update saga state<br/>{status: "pending_payment", error: "Payment method required"}
                    S->>R: Publish PaymentMethodRequired<br/>{accountId, subscriptionId}
                end
            end
        else Kill Bill Connection Failed
            S->>DB: Update saga state<br/>{status: "retrying", retryCount: +1}
            Note over S: Exponential backoff retry
        else Kill Bill Authentication Failed
            S->>DB: Update saga state<br/>{status: "failed", error: "Kill Bill auth failed"}
            Note over S: Alert operations team
        end
        
        S->>DB: Update saga state<br/>{currentStep: "subscription_created", subscriptionId}
        S->>R: Publish SubscriptionCreated<br/>{subscriptionId, accountId, ...}
        
    else Account Service Failed
        S->>DB: Update saga state<br/>{status: "compensation_required"}
        Note over S: No compensation needed - account creation failed
    else Event Timeout
        S->>DB: Update saga state<br/>{status: "timeout", error: "Processing timeout"}
        S->>R: Publish SubscriptionTimeout<br/>{correlationId}
    end

    Note over I: INVOICE SERVICE ERROR HANDLING
    alt Successful Event Consumption
        R->>I: Consume SubscriptionCreated
        
        I->>KB: Check Existing Invoice<br/>GET /1.0/kb/accounts/{accountId}/invoices?withItems=true
        
        alt Invoice Check Success
            alt Invoice already exists for current period
                KB-->>I: 200 OK<br/>{invoices: [...]}
                I->>I: Validate invoice state
                alt Invoice Already Paid
                    I->>DB: Update saga state<br/>{status: "completed", invoiceId}
                else Invoice Pending Payment
                    I->>DB: Update saga state<br/>{invoiceId, status: "pending_payment"}
                    I->>R: Publish PaymentRequired<br/>{invoiceId, amount}
                end
            else No invoice for current period
                I->>KB: Generate Invoice<br/>POST /1.0/kb/invoices<br/>{accountId, targetDate, dryRun: false}
                alt Invoice Generation Success
                    KB-->>I: 201 Created<br/>{invoiceId, invoiceNumber, amount}
                else Subscription Not Active
                    I->>DB: Update saga state<br/>{status: "failed", error: "Subscription inactive"}
                    I->>R: Publish InvoiceGenerationFailed<br/>{error: "Inactive subscription"}
                else Tax Calculation Failed
                    I->>DB: Update saga state<br/>{status: "retrying", error: "Tax calculation failed"}
                    Note over I: Retry with manual tax calculation
                else Invoice Template Error
                    I->>DB: Update saga state<br/>{status: "failed", error: "Template error"}
                    Note over I: Use default template and alert
                end
            end
        else Kill Bill Invoice API Failed
            I->>DB: Update saga state<br/>{status: "retrying", retryCount: +1}
            Note over I: Retry after delay
        end
        
        I->>DB: Update saga state<br/>{currentStep: "invoice_generated", status: "completed"}
        I->>R: Publish InvoiceGenerated<br/>{invoiceId, amount, ...}
        
    else Subscription Service Failed
        I->>DB: Update saga state<br/>{status: "compensation_required"}
        I->>R: Publish CompensateSubscription<br/>{subscriptionId: "cancel"}
    else Duplicate Invoice Prevention
        I->>I: Check invoice_tracking table by correlationId
        Note over I: Skip if already processed
    end

    Note over C,KB: STATUS TRACKING WITH ERROR HANDLING
    C->>K: GET /subscriptions/status/{correlationId}<br/>{authToken}
    
    alt Valid Request
        K->>DB: Query saga state<br/>{correlationId: uuid}
        
        alt Saga Found
            DB-->>K: Return saga data<br/>{status, currentStep, error, retryCount}
            
            alt Saga Completed Successfully
                K-->>C: 200 OK<br/>{status: "completed", progress: 100%}
            else Saga In Progress
                K-->>C: 200 OK<br/>{status: "in_progress", progress: 75%}
            else Saga Failed
                K-->>C: 200 OK<br/>{status: "failed", error: "detailed_error_message"}
            else Saga Retrying
                K-->>C: 200 OK<br/>{status: "retrying", retryCount: 2, nextRetry: "2024-01-01T12:30:00Z"}
            else Saga Requires Compensation
                K-->>C: 200 OK<br/>{status: "compensation_required", compensationActions: [...]}
            end
        else Saga Not Found
            K-->>C: 404 Not Found<br/>{error: "Saga not found"}
        end
    else Invalid Correlation ID
        K-->>C: 400 Bad Request<br/>{error: "Invalid correlation ID format"}
    else Unauthorized Access
        K-->>C: 401 Unauthorized<br/>{error: "Invalid token"}
    else Database Connection Failed
        K-->>C: 503 Service Unavailable<br/>{error: "Database temporarily unavailable"}
    end

    Note over C,KB: GET SUBSCRIPTION WITH ERROR HANDLING
    C->>K: GET /subscriptions<br/>{authToken}
    
    alt Valid Request
        K->>DB: Get user account mappings<br/>{userId}
        
        alt User Has Accounts
            DB-->>K: Return accounts<br/>{accounts: [...]}
            
            loop For each account
                K->>KB: Get Account Subscriptions<br/>GET /1.0/kb/accounts/{accountId}/subscriptions
                
                alt Kill Bill Response Success
                    KB-->>K: Return subscriptions<br/>{subscriptions: [...]}
                else Kill Bill Account Not Found
                    Note over K: Log warning, continue with other accounts
                else Kill Bill Timeout
                    Note over K: Mark account as temporarily unavailable
                else Kill Bill Service Down
                    K-->>C: 503 Service Unavailable<br/>{error: "Billing service temporarily down"}
                end
            end
            
            alt Subscriptions Found
                K-->>C: 200 OK<br/>{subscriptions: [...], some_failed: false}
            else No Active Subscriptions
                K-->>C: 200 OK<br/>{subscriptions: [], message: "No active subscriptions"}
            else Partial Failure
                K-->>C: 200 OK<br/>{subscriptions: [...], some_failed: true, errors: [...]}
            end
        else No User Accounts
            K-->>C: 200 OK<br/>{subscriptions: [], message: "No accounts found"}
        end
    else Invalid User Token
        K-->>C: 401 Unauthorized<br/>{error: "Invalid or expired token"}
    else User Not Found
        K-->>C: 404 Not Found<br/>{error: "User not found"}
    else Database Connection Failed
        K-->>C: 503 Service Unavailable<br/>{error: "Database temporarily unavailable"}
    end

    Note over C,KB: GLOBAL ERROR HANDLING PATTERNS
    Note over A,I: Circuit Breaker Pattern:<br/>- Open circuit after 5 consecutive failures<br/>- Half-open after 30 seconds<br/>- Close after 3 successful calls
    Note over A,I: Retry Strategy:<br/>- Exponential backoff: 1s, 2s, 4s, 8s<br/>- Max 5 retries for transient errors<br/>- Dead letter queue after max retries
    Note over A,I: Saga Compensation:<br/>- Account Created → Delete Account<br/>- Subscription Created → Cancel Subscription<br/>- Invoice Generated → Void Invoice
    Note over R: Message Durability:<br/>- All queues are durable<br/>- Messages are persistent<br/>- Publisher confirms enabled
    Note over DB: Database Resilience:<br/>- Connection pooling<br/>- Read replicas for queries<br/>- Automatic failover

    Note over K,I: All services deployed as containers with health checks
    Note over R: RabbitMQ cluster with high availability
    Note over DB: Supabase with automatic backups and point-in-time recovery
    Note over KB: Kill Bill with database replication and monitoring
```

# Error Handling Architecture

This document describes the comprehensive error handling system for the event-driven subscription flow.

## Table of Contents

1. [Overview](#overview)
2. [Error Classification](#error-classification)
3. [Retry Strategy](#retry-strategy)
4. [Dead Letter Queue (DLQ)](#dead-letter-queue-dlq)
5. [State Management](#state-management)
6. [Idempotency](#idempotency)
7. [Compensation Actions](#compensation-actions)
8. [Monitoring & Debugging](#monitoring--debugging)
9. [Error Codes Reference](#error-codes-reference)

---

## Overview

The subscription flow uses an event-driven architecture with the following components:

```BASH
┌─────────────┐     ┌──────────────┐     ┌─────────────────┐     ┌────────────────┐     ┌─────────────────┐
│   API       │────▶│   RabbitMQ   │────▶│ Account Service │────▶│  Subscription  │────▶│ Invoice Service │
│   Handler   │     │              │     │                 │     │    Service     │     │                 │
└─────────────┘     └──────────────┘     └─────────────────┘     └────────────────┘     └─────────────────┘
       │                   │                      │                       │                      │
       │                   │                      │                       │                      │
       ▼                   ▼                      ▼                       ▼                      ▼
┌───────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                      State Management System                                           │
│                                  (PostgreSQL via Supabase)                                            │
└───────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

### Error Handling Principles

1. **Fail Fast, Retry Smart**: Classify errors immediately and only retry transient failures
2. **State Tracking**: All state transitions are recorded for debugging and recovery
3. **Idempotency**: All handlers can safely process the same event multiple times
4. **Compensation**: Failed operations can be rolled back when needed
5. **Dead Letter Queue**: Permanently failed messages are preserved for analysis

---

## Error Classification

Errors are classified into three categories:

### Error Types

| Type | Description | Retry? | Example |
| ------ | ------------ | -------- | --------- |
| `TRANSIENT` | Temporary failures that may succeed on retry | ✅ Yes | Network timeout, service unavailable |
| `PERMANENT` | Failures that will never succeed | ❌ No | Invalid input, duplicate subscription |
| `PARTIAL` | Failures requiring compensation | ❌ No | Subscription created but invoice failed |

### Error Codes

```typescript
const ErrorCodes = {
  // Validation errors (PERMANENT)
  MISSING_PLAN_ID: "MISSING_PLAN_ID",
  INVALID_USER_ID: "INVALID_USER_ID",
  INVALID_EVENT_STRUCTURE: "INVALID_EVENT_STRUCTURE",

  // Duplicate/conflict errors (PERMANENT)
  DUPLICATE_SUBSCRIPTION: "DUPLICATE_SUBSCRIPTION",
  PENDING_SUBSCRIPTION_REQUEST: "PENDING_SUBSCRIPTION_REQUEST",

  // External service errors (TRANSIENT)
  KILLBILL_CONNECTION_ERROR: "KILLBILL_CONNECTION_ERROR",
  KILLBILL_TIMEOUT: "KILLBILL_TIMEOUT",
  RABBITMQ_CONNECTION_ERROR: "RABBITMQ_CONNECTION_ERROR",
  RABBITMQ_PUBLISH_ERROR: "RABBITMQ_PUBLISH_ERROR",

  // State management errors
  STATE_TRANSITION_FAILED: "STATE_TRANSITION_FAILED",
  INVALID_STATE_TRANSITION: "INVALID_STATE_TRANSITION",

  // Processing errors
  HANDLER_TIMEOUT: "HANDLER_TIMEOUT",
  MAX_RETRIES_EXCEEDED: "MAX_RETRIES_EXCEEDED",
};
```

### Classification Logic

Errors are automatically classified based on patterns:

```typescript
// Connection/Network errors → TRANSIENT
/connection.*refused|ECONNREFUSED|network.*error/i

// Timeout errors → TRANSIENT
/timeout|ETIMEDOUT|timed out/i

// Service unavailable → TRANSIENT
/503|service.*unavailable|temporarily.*unavailable/i

// Rate limiting → TRANSIENT
/429|rate.*limit|too many requests/i

// Validation errors → PERMANENT
/validation.*failed|invalid.*input|400.*bad.*request/i

// Not found → PERMANENT
/not.*found|404|does not exist/i

// Duplicate errors → PERMANENT
/duplicate|already exists|conflict|409/i
```

---

## Retry Strategy

### Exponential Backoff

Transient errors are retried with exponential backoff:

```typescript
const retryConfig = {
  maxRetries: 3,
  baseDelayMs: 1000,
  maxDelayMs: 30000,
  backoffMultiplier: 2,
  useJitter: true,
};

// Delay calculation:
// Attempt 0: 1000ms
// Attempt 1: 2000ms  
// Attempt 2: 4000ms
// Attempt 3: 8000ms (capped at maxDelayMs)
```

### Usage Example

```typescript
import { withRetry } from "../_shared/errors/index.ts";

// Wrap any async operation with retry
const result = await withRetry(
  () => killBillService.createAccount(userId),
  {
    maxRetries: 3,
    baseDelayMs: 1000,
    onRetry: (error, attempt, delay) => {
      logger.warn(`Retrying operation (attempt ${attempt})`, { delay, error });
    },
  }
);
```

### Message-Level Retries

RabbitMQ messages are retried at the consumer level:

1. Handler processes message
2. If transient error, message is republished with incremented `x-retry-count` header
3. After max retries, message is NACKed and routed to DLQ

---

## Dead Letter Queue (DLQ)

### Architecture

```BASH
┌─────────────────────┐
│ subscription-events │ (main exchange)
│      (topic)        │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐     Failed messages
│  subscription-      │────────────────────▶ ┌─────────────────────┐
│  requested          │                      │ subscription-events-│
│  (queue)            │                      │ dlx (dead letter    │
└─────────────────────┘                      │ exchange)           │
                                             └──────────┬──────────┘
                                                        │
                                                        ▼
                                             ┌─────────────────────┐
                                             │ subscription-dead-  │
                                             │ letter (queue)      │
                                             └─────────────────────┘
```

### DLQ Message Headers

Messages in the DLQ include these headers for debugging:

| Header | Description |
| -------- | ------------- |
| `x-retry-count` | Number of retry attempts |
| `x-original-event-id` | Original event ID |
| `x-last-error` | Last error message |
| `x-error-type` | Error classification (TRANSIENT/PERMANENT) |
| `x-error-code` | Specific error code |
| `x-death` | RabbitMQ death information |

### Processing DLQ Messages

DLQ messages can be:

1. **Analyzed**: Investigate root cause using error headers
2. **Requeued**: Move back to original queue after fixing issue
3. **Archived**: Store for audit purposes
4. **Discarded**: Remove after investigation

---

## State Management

### State Machine

The subscription request follows this state machine:

```BASH
                                    ┌─────────────┐
                                    │  cancelled  │
                                    └─────────────┘
                                          ▲
                                          │ (user cancellation)
                                          │
┌───────────┐     ┌──────────────┐     ┌──────────────────────┐
│ requested │────▶│ account_ready│────▶│ creating_subscription│
└───────────┘     └──────────────┘     └──────────────────────┘
     │                   │                        │
     │                   │                        │
     ▼                   ▼                        ▼
┌─────────┐        ┌─────────┐              ┌─────────┐
│ failed  │◀───────│ failed  │◀─────────────│ failed  │
└─────────┘        └─────────┘              └─────────┘
     │
     │ (retry)
     ▼
┌───────────┐
│ requested │
└───────────┘

     ┌──────────────────────┐     ┌───────────────────┐     ┌───────────┐
     │ subscription_created │────▶│ generating_invoice│────▶│ completed │
     └──────────────────────┘     └───────────────────┘     └───────────┘
                │                          │
                │                          │
                ▼                          ▼
          ┌─────────┐                ┌─────────┐
          │ failed  │                │ failed  │
          └─────────┘                └─────────┘
```

### Valid Transitions

```typescript
const VALID_STATE_TRANSITIONS = {
  "": ["requested"],
  "requested": ["account_ready", "failed", "cancelled"],
  "account_ready": ["creating_subscription", "failed", "cancelled"],
  "creating_subscription": ["subscription_created", "failed", "cancelled"],
  "subscription_created": ["generating_invoice", "failed", "cancelled"],
  "generating_invoice": ["completed", "failed", "cancelled"],
  "completed": [],
  "failed": ["requested"], // Allow retry
  "cancelled": [],
};
```

### Querying State

```typescript
// Get current state
const state = await subscriptionStateManager.getCurrentState(correlationId);

// Get state history
const history = await subscriptionStateManager.getHistory(correlationId);

// Check for pending requests
const hasPending = await subscriptionStateManager
  .hasPendingSubscriptionRequest(userId);
```

---

## Idempotency

### Handler Idempotency Pattern

Each service handler checks the current state before processing:

```typescript
async handleAccountReady(event: AccountReadyEvent) {
  // IDEMPOTENCY CHECK
  const currentState = await subscriptionStateManager.getCurrentState(
    event.correlationId
  );

  if (currentState) {
    const state = currentState.current_state;
    
    // Already past this stage - skip
    if (["subscription_created", "generating_invoice", "completed"]
        .includes(state)) {
      logger.info(`Skipping already processed event, state: ${state}`);
      return;
    }

    // In progress - check external state for recovery
    if (state === "creating_subscription") {
      const existing = await killBillService.getSubscription(userId);
      if (existing) {
        // Recover by transitioning state
        await subscriptionStateManager.transitionToSubscriptionCreated(...);
        return;
      }
    }

    // Failed state - allow retry
    if (state === "failed") {
      logger.info("Retrying failed operation");
    }
  }

  // Proceed with normal processing...
}
```

### Event Deduplication

Events include unique identifiers for deduplication:

```typescript
interface DomainEvent {
  eventId: string;       // Unique event ID (UUID)
  correlationId: string; // Tracks entire flow
  timestamp: string;     // ISO8601 timestamp
}
```

---

## Compensation Actions

When a subscription flow fails after partial completion, compensation actions can roll back changes:

### Available Compensations

| State | Compensation Action |
| ------- | --------------------- |
| `account_ready` | None needed - accounts can be reused |
| `subscription_created` | Cancel subscription in KillBill |
| `generating_invoice` | Void invoice + cancel subscription |

### Usage

```typescript
import {
  executeCompensation,
  buildCompensationContext,
} from "../_shared/errors/index.ts";

// Build context from failed state
const context = buildCompensationContext(
  correlationId,
  "subscription_created",
  "Invoice generation failed",
  { subscriptionId, accountId, userId }
);

// Execute compensation
const result = await executeCompensation(context, {
  markAsCancelled: true,
  reason: "Automated compensation after invoice failure",
});

if (result.success) {
  logger.info("Compensation completed successfully");
} else {
  logger.error("Compensation failed", { error: result.error });
}
```

---

## Monitoring & Debugging

### Key Metrics to Monitor

1. **Event Processing Rate**: Events processed per minute
2. **Error Rate**: Percentage of failed events
3. **DLQ Size**: Number of messages in dead letter queue
4. **Retry Rate**: Percentage of events requiring retry
5. **State Duration**: Time spent in each state

### Debugging Failed Requests

1. **Get correlation ID** from error response or logs
2. **Query state history**:

   ```sql
   SELECT * FROM get_entity_state_history(
     'subscription_request',
     'correlation-id-here',
     100
   );
   ```

3. **Check DLQ** for failed messages with same correlation ID
4. **Review error details** in state transitions:

   ```sql
   SELECT error_details, metadata 
   FROM state_transitions 
   WHERE entity_id = 'correlation-id-here' 
   AND to_state = 'failed';
   ```

### Log Correlation

All logs include `correlationId` for tracing:

```typescript
logger.info(handlerName, "Processing event", {
  correlationId: event.correlationId,
  userId: event.userId,
});
```

Search logs with: `correlationId=<uuid>`

---

## Error Codes Reference

### API Error Responses

| HTTP Status | Error Code | Description |
| ------------- | ------------ | ------------- |
| 400 | `MISSING_PLAN_ID` | planId not provided in request |
| 400 | `INVALID_EVENT_STRUCTURE` | Invalid JSON or request structure |
| 409 | `DUPLICATE_SUBSCRIPTION` | User already has active subscription |
| 409 | `PENDING_SUBSCRIPTION_REQUEST` | User has pending subscription request |
| 500 | `STATE_TRANSITION_FAILED` | Failed to record state transition |
| 500 | `INTERNAL_ERROR` | Unclassified internal error |
| 503 | `KILLBILL_CONNECTION_ERROR` | Cannot connect to KillBill |
| 503 | `RABBITMQ_PUBLISH_ERROR` | Failed to publish to RabbitMQ |

### Response Format

```json
{
  "code": "PENDING_SUBSCRIPTION_REQUEST",
  "message": "You have a pending subscription request in state: account_ready",
  "correlation_id": "550e8400-e29b-41d4-a716-446655440000",
  "details": "Optional additional error details"
}
```

---

## Files Reference

| File | Purpose |
| ------ | --------- |
| `_shared/errors/error-types.ts` | Error classification and types |
| `_shared/errors/retry-utils.ts` | Retry with exponential backoff |
| `_shared/errors/compensation.ts` | Rollback/compensation actions |
| `_shared/errors/index.ts` | Centralized exports |
| `_shared/rabbitmq.ts` | RabbitMQ with DLQ support |
| `_shared/services/state-management.ts` | State transitions with validation |

---

## Best Practices

1. **Always classify errors** before deciding how to handle them
2. **Use correlation IDs** in all logs and state transitions
3. **Check state before processing** to ensure idempotency
4. **Wrap external calls with retry** for transient failures
5. **Record error details** in state transitions for debugging
6. **Monitor DLQ size** and investigate root causes
7. **Test failure scenarios** with chaos engineering approaches
