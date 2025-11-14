# Event-Driven Implementation Guide for Kuala API

## 🎯 Overview

Panduan teknis implementasi event-driven architecture untuk Kuala API, termasuk contoh kode, konfigurasi, dan best practices.

## 🏗️ Implementation Architecture

### Event Flow Diagram

```mermaid
graph LR
    A[Client Request] --> B[API Gateway]
    B --> C[Command Handler]
    C --> D[Event Store]
    C --> E[Event Bus]

    E --> F[Payment Service]
    E --> G[Billing Service]
    E --> H[Notification Service]

    F --> I[External Payment Gateway]
    G --> J[Kill Bill]
    H --> K[Customer Notification]

    F --> E
    G --> E
    H --> E
```

## 📝 Event Schema Design

### Core Event Types

```typescript
// Base Event Interface
interface BaseEvent {
  eventId: string;
  eventType: string;
  aggregateId: string;
  aggregateType: string;
  version: number;
  timestamp: Date;
  correlationId?: string;
  causationId?: string;
  metadata: {
    userId?: string;
    source: string;
    traceId?: string;
  };
}

// Payment Events
interface PaymentInitiated extends BaseEvent {
  eventType: "PaymentInitiated";
  aggregateType: "Payment";
  data: {
    invoiceId: string;
    amount: number;
    currency: string;
    paymentMethodToken?: string;
    userId: string;
    metadata?: Record<string, any>;
  };
}

interface PaymentProcessed extends BaseEvent {
  eventType: "PaymentProcessed";
  aggregateType: "Payment";
  data: {
    paymentId: string;
    externalPaymentId: string;
    status: "success" | "failed" | "pending";
    gatewayResponse: Record<string, any>;
    processedAt: Date;
  };
}

// Subscription Events
interface SubscriptionRequested extends BaseEvent {
  eventType: "SubscriptionRequested";
  aggregateType: "Subscription";
  data: {
    userId: string;
    planId: string;
    interval: "month" | "year";
    promoCode?: string;
    paymentMethodToken?: string;
  };
}

interface SubscriptionCreated extends BaseEvent {
  eventType: "SubscriptionCreated";
  aggregateType: "Subscription";
  data: {
    subscriptionId: string;
    accountId: string;
    bundleId: string;
    planId: string;
    status: string;
    startDate: Date;
    billingPeriod: {
      start: Date;
      end: Date;
    };
  };
}
```

## 🔧 Implementation Components

### 1. Event Store Implementation

```typescript
// Event Store using PostgreSQL
class PostgreSQLEventStore {
  constructor(private db: DatabaseConnection) {}

  async saveEvent(event: BaseEvent): Promise<void> {
    const query = `
      INSERT INTO events (
        event_id, event_type, aggregate_id, aggregate_type,
        version, data, metadata, created_at
      ) VALUES ($1, $2, $3, $4, $5, $6, $7, $8)
    `;

    await this.db.query(query, [
      event.eventId,
      event.eventType,
      event.aggregateId,
      event.aggregateType,
      event.version,
      JSON.stringify(event.data),
      JSON.stringify(event.metadata),
      event.timestamp,
    ]);
  }

  async getEvents(aggregateId: string): Promise<BaseEvent[]> {
    const query = `
      SELECT * FROM events 
      WHERE aggregate_id = $1 
      ORDER BY version ASC
    `;

    const result = await this.db.query(query, [aggregateId]);
    return result.rows.map((row) => this.mapRowToEvent(row));
  }

  private mapRowToEvent(row: any): BaseEvent {
    return {
      eventId: row.event_id,
      eventType: row.event_type,
      aggregateId: row.aggregate_id,
      aggregateType: row.aggregate_type,
      version: row.version,
      timestamp: row.created_at,
      data: JSON.parse(row.data),
      metadata: JSON.parse(row.metadata),
    } as BaseEvent;
  }
}
```

### 2. Event Bus Implementation (Redis Streams)

```typescript
class RedisEventBus {
  constructor(private redis: RedisClient) {}

  async publish(event: BaseEvent): Promise<void> {
    const streamKey = `events:${event.aggregateType.toLowerCase()}`;

    await this.redis.xadd(
      streamKey,
      "*", // Auto-generate ID
      "eventId",
      event.eventId,
      "eventType",
      event.eventType,
      "aggregateId",
      event.aggregateId,
      "data",
      JSON.stringify(event.data),
      "metadata",
      JSON.stringify(event.metadata)
    );

    console.log(`Event published: ${event.eventType} for ${event.aggregateId}`);
  }

  async subscribe(
    streamKey: string,
    consumerGroup: string,
    consumerName: string,
    handler: (event: BaseEvent) => Promise<void>
  ): Promise<void> {
    try {
      // Create consumer group if it doesn't exist
      await this.redis.xgroup(
        "CREATE",
        streamKey,
        consumerGroup,
        "0",
        "MKSTREAM"
      );
    } catch (error) {
      // Group might already exist
      console.log(`Consumer group ${consumerGroup} already exists`);
    }

    while (true) {
      try {
        const messages = await this.redis.xreadgroup(
          "GROUP",
          consumerGroup,
          consumerName,
          "COUNT",
          10,
          "BLOCK",
          1000,
          "STREAMS",
          streamKey,
          ">"
        );

        if (messages && messages[0] && messages[0][1]) {
          for (const [messageId, fields] of messages[0][1]) {
            const event = this.parseMessage(fields);

            try {
              await handler(event);

              // Acknowledge message
              await this.redis.xack(streamKey, consumerGroup, messageId);
            } catch (error) {
              console.error(`Error processing event ${event.eventId}:`, error);
              // Implement retry logic here
            }
          }
        }
      } catch (error) {
        console.error("Error reading from stream:", error);
        await new Promise((resolve) => setTimeout(resolve, 5000)); // Wait before retry
      }
    }
  }

  private parseMessage(fields: string[]): BaseEvent {
    const fieldMap: Record<string, string> = {};
    for (let i = 0; i < fields.length; i += 2) {
      fieldMap[fields[i]] = fields[i + 1];
    }

    return {
      eventId: fieldMap.eventId,
      eventType: fieldMap.eventType,
      aggregateId: fieldMap.aggregateId,
      aggregateType: fieldMap.aggregateType || "Unknown",
      version: 1, // You might want to include version in the stream
      timestamp: new Date(),
      data: JSON.parse(fieldMap.data || "{}"),
      metadata: JSON.parse(fieldMap.metadata || "{}"),
    } as BaseEvent;
  }
}
```

### 3. Command Handlers

```typescript
// Payment Command Handler
class PaymentCommandHandler {
  constructor(
    private eventStore: PostgreSQLEventStore,
    private eventBus: RedisEventBus,
    private paymentGateway: PaymentGatewayService
  ) {}

  async initiatePayment(command: InitiatePaymentCommand): Promise<string> {
    const paymentId = generateId();
    const correlationId = generateCorrelationId();

    // Create and save event
    const event: PaymentInitiated = {
      eventId: generateId(),
      eventType: "PaymentInitiated",
      aggregateId: paymentId,
      aggregateType: "Payment",
      version: 1,
      timestamp: new Date(),
      correlationId,
      metadata: {
        userId: command.userId,
        source: "kuala-api",
        traceId: command.traceId,
      },
      data: {
        invoiceId: command.invoiceId,
        amount: command.amount,
        currency: command.currency,
        paymentMethodToken: command.paymentMethodToken,
        userId: command.userId,
      },
    };

    // Save to event store
    await this.eventStore.saveEvent(event);

    // Publish to event bus
    await this.eventBus.publish(event);

    return paymentId;
  }
}

interface InitiatePaymentCommand {
  invoiceId: string;
  amount: number;
  currency: string;
  paymentMethodToken?: string;
  userId: string;
  traceId?: string;
}
```

### 4. Event Handlers / Sagas

```typescript
// Payment Processing Saga
class PaymentProcessingSaga {
  constructor(
    private paymentGateway: PaymentGatewayService,
    private killBillService: KillBillService,
    private eventBus: RedisEventBus,
    private eventStore: PostgreSQLEventStore
  ) {}

  async handlePaymentInitiated(event: PaymentInitiated): Promise<void> {
    try {
      console.log(`Processing payment initiation: ${event.aggregateId}`);

      // Step 1: Process payment with gateway
      const gatewayResponse = await this.paymentGateway.processPayment({
        amount: event.data.amount,
        currency: event.data.currency,
        paymentMethodToken: event.data.paymentMethodToken,
        referenceId: event.aggregateId,
      });

      // Step 2: Create PaymentProcessed event
      const processedEvent: PaymentProcessed = {
        eventId: generateId(),
        eventType: "PaymentProcessed",
        aggregateId: event.aggregateId,
        aggregateType: "Payment",
        version: 2,
        timestamp: new Date(),
        correlationId: event.correlationId,
        causationId: event.eventId,
        metadata: event.metadata,
        data: {
          paymentId: event.aggregateId,
          externalPaymentId: gatewayResponse.paymentId,
          status: gatewayResponse.status,
          gatewayResponse: gatewayResponse,
          processedAt: new Date(),
        },
      };

      // Save and publish
      await this.eventStore.saveEvent(processedEvent);
      await this.eventBus.publish(processedEvent);
    } catch (error) {
      console.error(
        `Payment processing failed for ${event.aggregateId}:`,
        error
      );

      // Create PaymentFailed event
      const failedEvent = {
        eventId: generateId(),
        eventType: "PaymentFailed",
        aggregateId: event.aggregateId,
        aggregateType: "Payment",
        version: 2,
        timestamp: new Date(),
        correlationId: event.correlationId,
        causationId: event.eventId,
        metadata: event.metadata,
        data: {
          paymentId: event.aggregateId,
          error: error.message,
          failedAt: new Date(),
        },
      };

      await this.eventStore.saveEvent(failedEvent);
      await this.eventBus.publish(failedEvent);
    }
  }

  async handlePaymentProcessed(event: PaymentProcessed): Promise<void> {
    try {
      if (event.data.status === "success") {
        // Update Kill Bill with successful payment
        await this.killBillService.recordPayment({
          paymentId: event.data.externalPaymentId,
          amount: event.data.amount, // You might need to get this from earlier events
          // ... other Kill Bill payment data
        });

        console.log(`Payment ${event.aggregateId} recorded in Kill Bill`);
      }
    } catch (error) {
      console.error(`Failed to record payment in Kill Bill:`, error);
      // Implement compensation logic
    }
  }
}
```

### 5. API Endpoints

```typescript
// Hono.js Route Handler
import { Hono } from "hono";

const app = new Hono();

app.post("/invoices/:invoiceId/pay", async (c) => {
  try {
    const invoiceId = c.req.param("invoiceId");
    const { paymentMethodToken } = await c.req.json();
    const userId = c.get("userId"); // From auth middleware

    // Get invoice details
    const invoice = await getInvoice(invoiceId);
    if (!invoice) {
      return c.json({ error: "Invoice not found" }, 404);
    }

    // Initiate payment via command handler
    const paymentId = await paymentCommandHandler.initiatePayment({
      invoiceId,
      amount: invoice.amount,
      currency: invoice.currency,
      paymentMethodToken,
      userId,
      traceId: c.get("traceId"),
    });

    // Return 202 with payment ID
    return c.json(
      {
        paymentId,
        status: "initiated",
        message: "Payment processing started",
      },
      202
    );
  } catch (error) {
    console.error("Payment initiation error:", error);
    return c.json(
      {
        error: "Failed to initiate payment",
        details: error.message,
      },
      500
    );
  }
});

// Payment status endpoint
app.get("/payments/:paymentId/status", async (c) => {
  try {
    const paymentId = c.req.param("paymentId");

    // Get payment events from event store
    const events = await eventStore.getEvents(paymentId);

    // Build current payment state
    const paymentState = buildPaymentState(events);

    return c.json({
      paymentId,
      status: paymentState.status,
      amount: paymentState.amount,
      currency: paymentState.currency,
      createdAt: paymentState.createdAt,
      processedAt: paymentState.processedAt,
      lastUpdated: paymentState.lastUpdated,
    });
  } catch (error) {
    console.error("Payment status error:", error);
    return c.json(
      {
        error: "Failed to get payment status",
        details: error.message,
      },
      500
    );
  }
});

function buildPaymentState(events: BaseEvent[]) {
  const state = {
    status: "unknown",
    amount: 0,
    currency: "USD",
    createdAt: null,
    processedAt: null,
    lastUpdated: null,
  };

  for (const event of events) {
    switch (event.eventType) {
      case "PaymentInitiated":
        const initiated = event as PaymentInitiated;
        state.status = "initiated";
        state.amount = initiated.data.amount;
        state.currency = initiated.data.currency;
        state.createdAt = event.timestamp;
        break;

      case "PaymentProcessed":
        const processed = event as PaymentProcessed;
        state.status = processed.data.status;
        state.processedAt = event.timestamp;
        break;

      case "PaymentFailed":
        state.status = "failed";
        break;
    }

    state.lastUpdated = event.timestamp;
  }

  return state;
}
```

## 📊 Read Models (CQRS)

### Payment Status Read Model

```sql
-- Payment Status Table
CREATE TABLE payment_status (
  payment_id UUID PRIMARY KEY,
  invoice_id UUID,
  user_id UUID,
  status VARCHAR(50) NOT NULL,
  amount DECIMAL(12,2) NOT NULL,
  currency VARCHAR(3) NOT NULL,
  external_payment_id VARCHAR(255),
  gateway_response JSONB,
  created_at TIMESTAMP NOT NULL,
  processed_at TIMESTAMP,
  failed_at TIMESTAMP,
  error_message TEXT,
  retry_count INTEGER DEFAULT 0,
  last_updated TIMESTAMP NOT NULL DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_payment_status_user_id ON payment_status(user_id);
CREATE INDEX idx_payment_status_invoice_id ON payment_status(invoice_id);
CREATE INDEX idx_payment_status_status ON payment_status(status);
CREATE INDEX idx_payment_status_created_at ON payment_status(created_at);
```

### Read Model Projector

```typescript
class PaymentStatusProjector {
  constructor(private db: DatabaseConnection) {}

  async handlePaymentInitiated(event: PaymentInitiated): Promise<void> {
    const query = `
      INSERT INTO payment_status (
        payment_id, invoice_id, user_id, status, amount, currency, created_at, last_updated
      ) VALUES ($1, $2, $3, $4, $5, $6, $7, $8)
      ON CONFLICT (payment_id) DO UPDATE SET
        status = EXCLUDED.status,
        last_updated = EXCLUDED.last_updated
    `;

    await this.db.query(query, [
      event.aggregateId,
      event.data.invoiceId,
      event.data.userId,
      "initiated",
      event.data.amount,
      event.data.currency,
      event.timestamp,
      event.timestamp,
    ]);
  }

  async handlePaymentProcessed(event: PaymentProcessed): Promise<void> {
    const query = `
      UPDATE payment_status SET
        status = $1,
        external_payment_id = $2,
        gateway_response = $3,
        processed_at = $4,
        last_updated = $5
      WHERE payment_id = $6
    `;

    await this.db.query(query, [
      event.data.status,
      event.data.externalPaymentId,
      JSON.stringify(event.data.gatewayResponse),
      event.data.processedAt,
      event.timestamp,
      event.aggregateId,
    ]);
  }

  async handlePaymentFailed(event: any): Promise<void> {
    const query = `
      UPDATE payment_status SET
        status = 'failed',
        error_message = $1,
        failed_at = $2,
        retry_count = retry_count + 1,
        last_updated = $3
      WHERE payment_id = $4
    `;

    await this.db.query(query, [
      event.data.error,
      event.data.failedAt,
      event.timestamp,
      event.aggregateId,
    ]);
  }
}
```

## 🔍 Monitoring & Observability

### Event Metrics

```typescript
class EventMetrics {
  constructor(private metrics: MetricsCollector) {}

  recordEventPublished(eventType: string): void {
    this.metrics
      .counter("events_published_total", {
        event_type: eventType,
      })
      .inc();
  }

  recordEventProcessed(
    eventType: string,
    success: boolean,
    duration: number
  ): void {
    this.metrics
      .counter("events_processed_total", {
        event_type: eventType,
        success: success.toString(),
      })
      .inc();

    this.metrics
      .histogram("event_processing_duration_seconds", {
        event_type: eventType,
      })
      .observe(duration / 1000);
  }

  recordSagaStep(sagaType: string, step: string, success: boolean): void {
    this.metrics
      .counter("saga_steps_total", {
        saga_type: sagaType,
        step,
        success: success.toString(),
      })
      .inc();
  }
}
```

### Health Checks

```typescript
app.get("/health", async (c) => {
  const checks = await Promise.allSettled([
    checkEventStore(),
    checkEventBus(),
    checkDatabase(),
    checkExternalServices(),
  ]);

  const health = {
    status: "healthy",
    timestamp: new Date().toISOString(),
    checks: {
      eventStore: checks[0].status === "fulfilled" ? "healthy" : "unhealthy",
      eventBus: checks[1].status === "fulfilled" ? "healthy" : "unhealthy",
      database: checks[2].status === "fulfilled" ? "healthy" : "unhealthy",
      externalServices:
        checks[3].status === "fulfilled" ? "healthy" : "unhealthy",
    },
  };

  // If any check failed, mark overall as unhealthy
  const hasFailures = Object.values(health.checks).includes("unhealthy");
  if (hasFailures) {
    health.status = "unhealthy";
  }

  return c.json(health, hasFailures ? 503 : 200);
});
```

## 🔧 Configuration

### Environment Configuration

```typescript
interface EventDrivenConfig {
  redis: {
    host: string;
    port: number;
    password?: string;
    db: number;
  };
  database: {
    host: string;
    port: number;
    database: string;
    username: string;
    password: string;
  };
  eventStore: {
    tableName: string;
    batchSize: number;
  };
  eventBus: {
    streamPrefix: string;
    consumerGroup: string;
    maxRetries: number;
    retryDelay: number;
  };
  monitoring: {
    metricsPort: number;
    enableTracing: boolean;
  };
}

const config: EventDrivenConfig = {
  redis: {
    host: process.env.REDIS_HOST || "localhost",
    port: parseInt(process.env.REDIS_PORT || "6379"),
    password: process.env.REDIS_PASSWORD,
    db: parseInt(process.env.REDIS_DB || "0"),
  },
  database: {
    host: process.env.DB_HOST || "localhost",
    port: parseInt(process.env.DB_PORT || "5432"),
    database: process.env.DB_NAME || "kuala",
    username: process.env.DB_USER || "postgres",
    password: process.env.DB_PASSWORD || "",
  },
  eventStore: {
    tableName: "events",
    batchSize: 100,
  },
  eventBus: {
    streamPrefix: "events:",
    consumerGroup: "kuala-api",
    maxRetries: 3,
    retryDelay: 5000,
  },
  monitoring: {
    metricsPort: parseInt(process.env.METRICS_PORT || "9090"),
    enableTracing: process.env.ENABLE_TRACING === "true",
  },
};
```

## 🚀 Deployment

### Docker Compose for Development

```yaml
version: "3.8"

services:
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    command: redis-server --appendonly yes

  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: kuala
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: password
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./sql/init.sql:/docker-entrypoint-initdb.d/init.sql

  kuala-api:
    build: .
    ports:
      - "8080:8080"
    environment:
      - REDIS_HOST=redis
      - DB_HOST=postgres
      - DB_PASSWORD=password
    depends_on:
      - redis
      - postgres
    volumes:
      - ./logs:/app/logs

volumes:
  redis_data:
  postgres_data:
```

### Database Migration

```sql
-- init.sql
-- Event Store Table
CREATE TABLE IF NOT EXISTS events (
  id SERIAL PRIMARY KEY,
  event_id UUID NOT NULL UNIQUE,
  event_type VARCHAR(100) NOT NULL,
  aggregate_id UUID NOT NULL,
  aggregate_type VARCHAR(100) NOT NULL,
  version INTEGER NOT NULL,
  data JSONB NOT NULL,
  metadata JSONB NOT NULL DEFAULT '{}',
  created_at TIMESTAMP NOT NULL DEFAULT NOW()
);

-- Indexes for performance
CREATE INDEX IF NOT EXISTS idx_events_aggregate_id ON events(aggregate_id);
CREATE INDEX IF NOT EXISTS idx_events_event_type ON events(event_type);
CREATE INDEX IF NOT EXISTS idx_events_created_at ON events(created_at);
CREATE INDEX IF NOT EXISTS idx_events_aggregate_version ON events(aggregate_id, version);

-- Payment Status Read Model
CREATE TABLE IF NOT EXISTS payment_status (
  payment_id UUID PRIMARY KEY,
  invoice_id UUID,
  user_id UUID,
  status VARCHAR(50) NOT NULL,
  amount DECIMAL(12,2) NOT NULL,
  currency VARCHAR(3) NOT NULL,
  external_payment_id VARCHAR(255),
  gateway_response JSONB,
  created_at TIMESTAMP NOT NULL,
  processed_at TIMESTAMP,
  failed_at TIMESTAMP,
  error_message TEXT,
  retry_count INTEGER DEFAULT 0,
  last_updated TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_payment_status_user_id ON payment_status(user_id);
CREATE INDEX IF NOT EXISTS idx_payment_status_invoice_id ON payment_status(invoice_id);
CREATE INDEX IF NOT EXISTS idx_payment_status_status ON payment_status(status);

-- Subscription Status Read Model
CREATE TABLE IF NOT EXISTS subscription_status (
  subscription_id UUID PRIMARY KEY,
  user_id UUID NOT NULL,
  plan_id VARCHAR(50) NOT NULL,
  status VARCHAR(50) NOT NULL,
  account_id VARCHAR(100),
  bundle_id VARCHAR(100),
  current_period_start TIMESTAMP,
  current_period_end TIMESTAMP,
  created_at TIMESTAMP NOT NULL,
  last_updated TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_subscription_status_user_id ON subscription_status(user_id);
CREATE INDEX IF NOT EXISTS idx_subscription_status_status ON subscription_status(status);
```

## 📈 Testing Strategy

### Event Testing

```typescript
describe("PaymentProcessingSaga", () => {
  let saga: PaymentProcessingSaga;
  let mockEventStore: jest.Mocked<PostgreSQLEventStore>;
  let mockEventBus: jest.Mocked<RedisEventBus>;
  let mockPaymentGateway: jest.Mocked<PaymentGatewayService>;

  beforeEach(() => {
    mockEventStore = createMockEventStore();
    mockEventBus = createMockEventBus();
    mockPaymentGateway = createMockPaymentGateway();

    saga = new PaymentProcessingSaga(
      mockPaymentGateway,
      mockKillBillService,
      mockEventBus,
      mockEventStore
    );
  });

  it("should process payment successfully", async () => {
    // Arrange
    const paymentInitiated: PaymentInitiated = {
      eventId: "test-event-id",
      eventType: "PaymentInitiated",
      aggregateId: "payment-123",
      aggregateType: "Payment",
      version: 1,
      timestamp: new Date(),
      data: {
        invoiceId: "inv-123",
        amount: 100.0,
        currency: "USD",
        userId: "user-123",
      },
      metadata: { source: "test" },
    };

    mockPaymentGateway.processPayment.mockResolvedValue({
      paymentId: "gateway-payment-123",
      status: "success",
      transactionId: "txn-123",
    });

    // Act
    await saga.handlePaymentInitiated(paymentInitiated);

    // Assert
    expect(mockPaymentGateway.processPayment).toHaveBeenCalledWith({
      amount: 100.0,
      currency: "USD",
      paymentMethodToken: undefined,
      referenceId: "payment-123",
    });

    expect(mockEventStore.saveEvent).toHaveBeenCalledWith(
      expect.objectContaining({
        eventType: "PaymentProcessed",
        aggregateId: "payment-123",
        data: expect.objectContaining({
          status: "success",
          externalPaymentId: "gateway-payment-123",
        }),
      })
    );
  });
});
```

Ini adalah panduan implementasi lengkap untuk event-driven architecture di Kuala API. Dokumentasi ini mencakup semua aspek teknis yang diperlukan untuk implementasi yang sukses.
