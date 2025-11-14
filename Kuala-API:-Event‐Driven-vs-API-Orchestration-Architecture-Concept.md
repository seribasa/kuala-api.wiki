# Kuala API: Event-Driven vs API Orchestration Architecture Concept

## 🎯 Executive Summary

Dokumen ini menganalisis implementasi event-driven architecture untuk Kuala API yang saat ini menggunakan API orchestration pattern. Kami akan mengidentifikasi API mana yang sebaiknya diimplementasikan dengan event-driven, risiko dari tetap menggunakan API orchestration, dan tools yang direkomendasikan.

## 🏗️ Current Architecture Analysis

### Current State: API Orchestration Pattern

```mermaid
graph TD
    A[Client] --> B[Kuala API]
    B --> C[Supabase Auth]
    B --> D[Kill Bill]
    B --> E[Bayeu Payment Gateway]

    subgraph "Synchronous Flow"
        B --> F[Create Account]
        F --> G[Create Subscription]
        G --> H[Generate Invoice]
        H --> I[Process Payment]
    end
```

**Karakteristik saat ini:**

- Synchronous request-response pattern
- Direct API calls ke external services
- Tight coupling antar services
- Sequential processing untuk complex workflows

## 📊 API Analysis Matrix

| API Category                | Current Pattern | Event-Driven Priority  | Complexity | Impact   |
| --------------------------- | --------------- | ---------------------- | ---------- | -------- |
| **Authentication**          | Orchestration   | 🟡 Medium              | Low        | Medium   |
| **Subscription Management** | Orchestration   | 🔴 High                | High       | High     |
| **Billing & Invoices**      | Orchestration   | 🔴 High                | High       | High     |
| **Payment Processing**      | Orchestration   | 🔴 Critical            | High       | Critical |
| **Webhooks**                | Event-Driven ✅ | 🟢 Already implemented | Medium     | High     |
| **User Management**         | Orchestration   | 🟡 Medium              | Low        | Low      |

## 🚀 Recommended Event-Driven Implementation

### 1. **Critical Priority APIs**

#### A. Payment Processing (`/invoices/{id}/pay`)

**Current Flow:**

```text
Client → Kuala API → Bayeu Gateway → Kill Bill → Response
```

**Proposed Event-Driven Flow:**

```mermaid
sequenceDiagram
    participant C as Client
    participant K as Kuala API
    participant E as Event Bus
    participant B as Bayeu Service
    participant KB as Kill Bill
    participant N as Notification Service

    C->>K: POST /invoices/123/pay
    K->>E: Publish PaymentInitiated
    K-->>C: 202 Accepted (payment_id)

    E->>B: PaymentInitiated Event
    B->>B: Process Payment
    B->>E: Publish PaymentProcessed

    E->>KB: PaymentProcessed Event
    KB->>KB: Update Invoice Status
    KB->>E: Publish InvoiceUpdated

    E->>N: InvoiceUpdated Event
    N->>C: Webhook/Push Notification
```

**Benefits:**

- ✅ Asynchronous payment processing
- ✅ Better resilience untuk payment failures
- ✅ Retry mechanism untuk failed payments
- ✅ Real-time status updates via webhooks

#### B. Subscription Management (`/subscriptions`)

**Current Flow:**

```text
Create Subscription → Create Account → Setup Billing → Generate Invoice
```

**Proposed Event-Driven Flow:**

```mermaid
sequenceDiagram
    participant C as Client
    participant K as Kuala API
    participant E as Event Bus
    participant A as Account Service
    participant S as Subscription Service
    participant I as Invoice Service

    C->>K: POST /subscriptions
    K->>E: Publish SubscriptionRequested
    K-->>C: 202 Accepted (subscription_id)

    E->>A: SubscriptionRequested Event
    A->>A: Create/Link Account
    A->>E: Publish AccountReady

    E->>S: AccountReady Event
    S->>S: Create Subscription
    S->>E: Publish SubscriptionCreated

    E->>I: SubscriptionCreated Event
    I->>I: Generate Invoice
    I->>E: Publish InvoiceGenerated
```

#### C. Billing & Invoice Generation (`/invoices`)

**Event-Driven Benefits:**

- ✅ Automatic invoice generation berdasarkan subscription events
- ✅ Proration handling untuk upgrades/downgrades
- ✅ Dunning management untuk failed payments

### 2. **Medium Priority APIs**

#### A. Authentication Events

- Login success/failure tracking
- Session expiration handling
- Security monitoring events

#### B. User Management Events

- User profile updates
- Permission changes
- Audit trail events

## ⚠️ Risks of Staying with API Orchestration

### 1. **Scalability Risks**

| Risk                     | Impact | Probability | Mitigation                 |
| ------------------------ | ------ | ----------- | -------------------------- |
| **Timeout Cascades**     | High   | High        | Implement circuit breakers |
| **Resource Bottlenecks** | Medium | Medium      | Load balancing, caching    |
| **Database Locking**     | High   | Medium      | Event sourcing pattern     |

### 2. **Reliability Risks**

```mermaid
graph TD
    A[Payment Request] --> B{Bayeu Gateway}
    B -->|Timeout| C[Payment Failed]
    B -->|Success| D{Kill Bill}
    D -->|Timeout| E[Inconsistent State]
    D -->|Success| F[Payment Complete]

    C --> G[Manual Recovery Required]
    E --> H[Data Reconciliation Required]
```

**Critical Issues:**

- 🚨 **Partial Failures**: Payment processed but invoice not updated
- 🚨 **Data Inconsistency**: Different states across services
- 🚨 **Manual Recovery**: Operations team intervention required
- 🚨 **Customer Experience**: Payment uncertainty

### 3. **Performance Risks**

- **Latency Accumulation**: Sequential API calls increase response time
- **Memory Usage**: Holding connections during long operations
- **Rate Limiting**: External service limits affecting throughput

### 4. **Business Risks**

- **Revenue Loss**: Failed payments not properly retried
- **Compliance Issues**: Audit trail gaps
- **Customer Satisfaction**: Poor payment experience

## 🛠️ Recommended Tools & Technologies

### 1. **Event Streaming Platform**

#### Option A: **Apache Kafka** ⭐ (Recommended)

```yaml
# Kafka Configuration Example
topics:
  payment-events:
    partitions: 12
    replication-factor: 3
    retention: 7d
  subscription-events:
    partitions: 6
    replication-factor: 3
    retention: 30d
  billing-events:
    partitions: 6
    replication-factor: 3
    retention: 90d

producers:
  acks: all
  retries: 3
  batch-size: 16384

consumers:
  enable-auto-commit: false
  isolation-level: read-committed
```

**Pros:**

- ✅ High throughput (1M+ messages/second)
- ✅ Strong durability guarantees
- ✅ Rich ecosystem (Kafka Connect, Schema Registry)
- ✅ Industry standard untuk financial systems

#### Option B: **Redis Streams**

```javascript
// Redis Streams Configuration
const streamConfig = {
  "payment-stream": {
    maxLength: 10000,
    trimming: "APPROXIMATE",
  },
  "subscription-stream": {
    maxLength: 5000,
    trimming: "EXACT",
  },
};
```

**Pros:**

- ✅ Lower operational complexity
- ✅ Built-in persistence
- ✅ Good for simple event patterns

#### Option C: **AWS EventBridge**

```yaml
# EventBridge Rules
rules:
  payment-processing:
    source: "kuala.payments"
    detail-type: "Payment Initiated"
    targets:
      - bayeu-service
      - audit-service

  subscription-lifecycle:
    source: "kuala.subscriptions"
    detail-type: "Subscription Created"
    targets:
      - billing-service
      - notification-service
```

**Pros:**

- ✅ Serverless, fully managed
- ✅ Built-in schema registry
- ✅ AWS ecosystem integration

### 2. **Event Sourcing & CQRS**

#### **Event Store**

```typescript
// Event Store Schema
interface PaymentEvent {
  eventId: string;
  aggregateId: string; // payment_id
  eventType: "PaymentInitiated" | "PaymentProcessed" | "PaymentFailed";
  eventData: any;
  metadata: {
    userId: string;
    timestamp: Date;
    version: number;
  };
}

// Event Store Implementation
class PaymentAggregate {
  private events: PaymentEvent[] = [];

  initiatePayment(paymentData: PaymentData) {
    const event = new PaymentInitiated(paymentData);
    this.applyEvent(event);
    return event;
  }

  processPayment(result: PaymentResult) {
    const event = new PaymentProcessed(result);
    this.applyEvent(event);
    return event;
  }
}
```

#### **Read Models (CQRS)**

```sql
-- Payment Status Read Model
CREATE TABLE payment_status (
  payment_id UUID PRIMARY KEY,
  invoice_id UUID,
  user_id UUID,
  status VARCHAR(50),
  amount DECIMAL(12,2),
  currency VARCHAR(3),
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  retry_count INTEGER DEFAULT 0
);

-- Subscription Status Read Model
CREATE TABLE subscription_status (
  subscription_id UUID PRIMARY KEY,
  user_id UUID,
  plan_id VARCHAR(50),
  status VARCHAR(50),
  current_period_start TIMESTAMP,
  current_period_end TIMESTAMP,
  billing_account_id VARCHAR(100)
);
```

### 3. **Saga Pattern Implementation**

#### **Payment Processing Saga**

```typescript
class PaymentProcessingSaga {
  async handle(event: PaymentInitiated) {
    const steps = [
      () => this.validatePayment(event),
      () => this.processWithBayeu(event),
      () => this.updateKillBill(event),
      () => this.notifyUser(event),
    ];

    await this.executeSteps(steps);
  }

  async compensate(failedStep: string, context: any) {
    const compensations = {
      processWithBayeu: () => this.refundPayment(context),
      updateKillBill: () => this.revertInvoice(context),
      notifyUser: () => this.sendFailureNotification(context),
    };

    await compensations[failedStep]?.();
  }
}
```

### 4. **Message Queue Systems**

#### **RabbitMQ with Dead Letter Queues**

```yaml
# RabbitMQ Configuration
queues:
  payment-processing:
    durable: true
    dead-letter-exchange: payment-dlx
    max-retries: 3

  subscription-management:
    durable: true
    dead-letter-exchange: subscription-dlx
    max-retries: 5

exchanges:
  payment-events:
    type: topic
    durable: true
  subscription-events:
    type: topic
    durable: true
```

### 5. **Monitoring & Observability**

#### **Event Tracking**

```typescript
// Event Metrics
interface EventMetrics {
  eventType: string;
  processingTime: number;
  retryCount: number;
  success: boolean;
  errorType?: string;
}

// Distributed Tracing
import { trace } from "@opentelemetry/api";

class PaymentEventHandler {
  async handlePaymentInitiated(event: PaymentEvent) {
    const span = trace.getActiveTracer().startSpan("payment-processing");
    span.setAttributes({
      "payment.id": event.paymentId,
      "payment.amount": event.amount,
      "user.id": event.userId,
    });

    try {
      await this.processPayment(event);
      span.setStatus({ code: SpanStatusCode.OK });
    } catch (error) {
      span.setStatus({
        code: SpanStatusCode.ERROR,
        message: error.message,
      });
      throw error;
    } finally {
      span.end();
    }
  }
}
```

## 🗺️ Implementation Roadmap

### Phase 1: Foundation (Month 1-2)

- [ ] Setup Kafka cluster atau Redis Streams
- [ ] Implement basic event infrastructure
- [ ] Create event schemas dan registry
- [ ] Setup monitoring dan alerting

### Phase 2: Payment Events (Month 2-3)

- [ ] Implement payment processing events
- [ ] Build payment saga pattern
- [ ] Setup retry mechanisms
- [ ] Migrate payment API to event-driven

### Phase 3: Subscription Events (Month 3-4)

- [ ] Implement subscription lifecycle events
- [ ] Build subscription management saga
- [ ] Setup billing automation
- [ ] Migrate subscription API

### Phase 4: Full Event-Driven (Month 4-6)

- [ ] Complete all remaining APIs
- [ ] Implement event sourcing
- [ ] Setup CQRS read models
- [ ] Performance optimization

## 📈 Success Metrics

### Technical Metrics

- **Event Processing Latency**: < 100ms P99
- **Event Delivery Guarantee**: > 99.9%
- **System Availability**: > 99.95%
- **Recovery Time**: < 5 minutes

### Business Metrics

- **Payment Success Rate**: > 99%
- **Customer Satisfaction**: > 4.5/5
- **Revenue Loss Reduction**: > 90%
- **Manual Intervention**: < 5 cases/month

## 🔧 Development Guidelines

### Event Design Principles

```typescript
// Good Event Design
interface PaymentInitiated {
  eventId: string;
  eventType: "PaymentInitiated";
  aggregateId: string; // payment_id
  version: number;
  timestamp: Date;
  data: {
    userId: string;
    invoiceId: string;
    amount: number;
    currency: string;
    paymentMethodToken?: string;
  };
  metadata: {
    correlationId: string;
    causationId: string;
    source: "kuala-api";
  };
}
```

### Error Handling Strategy

```typescript
class EventErrorHandler {
  async handleFailedEvent(event: any, error: Error, context: any) {
    // 1. Log error dengan correlation ID
    logger.error("Event processing failed", {
      eventId: event.eventId,
      eventType: event.eventType,
      error: error.message,
      correlationId: context.correlationId,
    });

    // 2. Determine retry strategy
    const retryPolicy = this.getRetryPolicy(event.eventType);

    if (context.retryCount < retryPolicy.maxRetries) {
      // 3. Schedule retry dengan exponential backoff
      await this.scheduleRetry(event, context, retryPolicy);
    } else {
      // 4. Send to dead letter queue
      await this.sendToDeadLetterQueue(event, error, context);

      // 5. Trigger compensation if needed
      await this.triggerCompensation(event, context);
    }
  }
}
```

## 🎯 Conclusion

### Recommendation: Implement Hybrid Approach

1. **Start with Critical APIs**: Payment processing dan subscription management
2. **Use Proven Tools**: Kafka untuk production, Redis Streams untuk development
3. **Implement Gradually**: Phase-by-phase migration dengan backward compatibility
4. **Monitor Closely**: Comprehensive observability dari day one

Event-driven architecture akan memberikan:

- ✅ **Better Scalability**: Handle 10x more transactions
- ✅ **Improved Reliability**: 99.9% payment success rate
- ✅ **Enhanced Customer Experience**: Real-time updates
- ✅ **Operational Efficiency**: 90% reduction dalam manual interventions

**Next Steps:**

1. Review dan approve architecture concept
2. Setup development environment dengan Kafka/Redis
3. Implement payment processing events sebagai pilot project
4. Measure results dan iterate based on learnings
