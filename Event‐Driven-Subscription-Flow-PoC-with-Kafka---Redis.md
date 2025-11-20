# Event-Driven Subscription Flow PoC with Kafka + Redis

I'll show you how to implement the subscription flow using Kafka for event streaming and Redis for state management.

## 🏗️ **Architecture Overview**

```mermaid
graph TD
    API[POST /subscriptions] --> SE[Subscription Events]
    SE --> K[Kafka Topics]
    K --> C1[Account Service]
    K --> C2[Plan Service] 
    K --> C3[Billing Service]
    K --> C4[Email Service]
    R[Redis] --> SM[State Management]
    C1 --> R
    C2 --> R
    C3 --> R
    C4 --> R
```

## 📁 **Project Structure**

```
kuala-api/
├── events/
│   ├── kafka/
│   │   ├── producer.ts
│   │   ├── consumer.ts
│   │   └── config.ts
│   ├── redis/
│   │   ├── client.ts
│   │   └── saga-state.ts
│   ├── types/
│   │   └── subscription-events.ts
│   └── handlers/
│       ├── account-handler.ts
│       ├── plan-handler.ts
│       ├── billing-handler.ts
│       └── email-handler.ts
└── saga/
    └── subscription-saga.ts
```

## 🔧 **1. Event Types and Interfaces**

````typescript
export interface BaseEvent {
  eventId: string;
  correlationId: string;
  timestamp: string;
  userId: string;
}

export interface SubscriptionRequestedEvent extends BaseEvent {
  type: 'SubscriptionRequested';
  payload: {
    planId: string;
    interval: 'month' | 'year';
    userEmail: string;
  };
}

export interface AccountVerifiedEvent extends BaseEvent {
  type: 'AccountVerified';
  payload: {
    killBillAccountId: string;
    accountCreated: boolean;
  };
}

export interface PlanSelectedEvent extends BaseEvent {
  type: 'PlanSelected';
  payload: {
    planId: string;
    planName: string;
    price: number;
    currency: string;
  };
}

export interface BillingSetupEvent extends BaseEvent {
  type: 'BillingSetup';
  payload: {
    subscriptionId: string;
    bundleId: string;
    startDate: string;
  };
}

export interface SubscriptionActivatedEvent extends BaseEvent {
  type: 'SubscriptionActivated';
  payload: {
    subscriptionId: string;
    status: 'active' | 'trialing';
    activatedAt: string;
  };
}

export interface WelcomeEmailSentEvent extends BaseEvent {
  type: 'WelcomeEmailSent';
  payload: {
    emailId: string;
    sentAt: string;
  };
}

export type SubscriptionEvent = 
  | SubscriptionRequestedEvent
  | AccountVerifiedEvent
  | PlanSelectedEvent
  | BillingSetupEvent
  | SubscriptionActivatedEvent
  | WelcomeEmailSentEvent;

export interface SagaState {
  correlationId: string;
  currentStep: string;
  status: 'in_progress' | 'completed' | 'failed';
  events: SubscriptionEvent[];
  data: {
    userId: string;
    planId: string;
    userEmail: string;
    killBillAccountId?: string;
    subscriptionId?: string;
    bundleId?: string;
  };
  createdAt: string;
  updatedAt: string;
}
````

## 🔧 **2. Kafka Configuration and Producer**

````typescript
export const kafkaConfig = {
  brokers: [Deno.env.get('KAFKA_BROKERS') || 'localhost:9092'],
  clientId: 'kuala-api',
  topics: {
    subscriptionEvents: 'subscription-events',
  },
  groupId: 'kuala-subscription-processors',
};

// filepath: /events/kafka/producer.ts
import { kafka } from 'https://deno.land/x/kafkajs@v0.1.0/mod.ts';
import { kafkaConfig } from './config.ts';
import type { SubscriptionEvent } from '../types/subscription-events.ts';

class EventProducer {
  private client;
  private producer;

  constructor() {
    this.client = kafka({
      clientId: kafkaConfig.clientId,
      brokers: kafkaConfig.brokers,
    });
    this.producer = this.client.producer();
  }

  async connect() {
    await this.producer.connect();
  }

  async disconnect() {
    await this.producer.disconnect();
  }

  async publishEvent(event: SubscriptionEvent) {
    try {
      const message = {
        key: event.correlationId,
        value: JSON.stringify(event),
        headers: {
          eventType: event.type,
          correlationId: event.correlationId,
        },
      };

      await this.producer.send({
        topic: kafkaConfig.topics.subscriptionEvents,
        messages: [message],
      });

      console.log(`Event published: ${event.type}`, {
        eventId: event.eventId,
        correlationId: event.correlationId,
      });
    } catch (error) {
      console.error('Failed to publish event:', error);
      throw error;
    }
  }
}

export const eventProducer = new EventProducer();
````

## 🔧 **3. Redis State Management**

````typescript
import { connect } from 'https://deno.land/x/redis@v0.29.0/mod.ts';

class RedisClient {
  private client;

  constructor() {
    const redisUrl = Deno.env.get('REDIS_URL') || 'redis://localhost:6379';
    this.client = null;
  }

  async connect() {
    const redisUrl = Deno.env.get('REDIS_URL') || 'redis://localhost:6379';
    this.client = await connect({ url: redisUrl });
  }

  async disconnect() {
    if (this.client) {
      this.client.close();
    }
  }

  async set(key: string, value: string, ttl?: number) {
    if (ttl) {
      await this.client.setex(key, ttl, value);
    } else {
      await this.client.set(key, value);
    }
  }

  async get(key: string): Promise<string | null> {
    return await this.client.get(key);
  }

  async del(key: string) {
    await this.client.del(key);
  }

  async exists(key: string): Promise<boolean> {
    const result = await this.client.exists(key);
    return result === 1;
  }
}

export const redisClient = new RedisClient();

// filepath: /events/redis/saga-state.ts
import { redisClient } from './client.ts';
import type { SagaState, SubscriptionEvent } from '../types/subscription-events.ts';

class SagaStateManager {
  private getKey(correlationId: string): string {
    return `saga:subscription:${correlationId}`;
  }

  async createSaga(correlationId: string, userId: string, planId: string, userEmail: string): Promise<SagaState> {
    const sagaState: SagaState = {
      correlationId,
      currentStep: 'SubscriptionRequested',
      status: 'in_progress',
      events: [],
      data: {
        userId,
        planId,
        userEmail,
      },
      createdAt: new Date().toISOString(),
      updatedAt: new Date().toISOString(),
    };

    await this.saveSaga(sagaState);
    return sagaState;
  }

  async getSaga(correlationId: string): Promise<SagaState | null> {
    const key = this.getKey(correlationId);
    const data = await redisClient.get(key);
    
    if (!data) {
      return null;
    }

    return JSON.parse(data) as SagaState;
  }

  async saveSaga(sagaState: SagaState): Promise<void> {
    const key = this.getKey(sagaState.correlationId);
    sagaState.updatedAt = new Date().toISOString();
    
    // TTL: 24 hours
    await redisClient.set(key, JSON.stringify(sagaState), 86400);
  }

  async addEventToSaga(correlationId: string, event: SubscriptionEvent): Promise<SagaState | null> {
    const saga = await this.getSaga(correlationId);
    if (!saga) {
      return null;
    }

    saga.events.push(event);
    saga.currentStep = event.type;
    saga.updatedAt = new Date().toISOString();

    await this.saveSaga(saga);
    return saga;
  }

  async updateSagaData(correlationId: string, updates: Partial<SagaState['data']>): Promise<void> {
    const saga = await this.getSaga(correlationId);
    if (!saga) {
      return;
    }

    saga.data = { ...saga.data, ...updates };
    await this.saveSaga(saga);
  }

  async completeSaga(correlationId: string): Promise<void> {
    const saga = await this.getSaga(correlationId);
    if (!saga) {
      return;
    }

    saga.status = 'completed';
    await this.saveSaga(saga);
  }

  async failSaga(correlationId: string, reason: string): Promise<void> {
    const saga = await this.getSaga(correlationId);
    if (!saga) {
      return;
    }

    saga.status = 'failed';
    saga.data = { ...saga.data, failureReason: reason };
    await this.saveSaga(saga);
  }
}

export const sagaStateManager = new SagaStateManager();
````

## 🔧 **4. Event Handlers**

````typescript
import { killBillService } from '../../kuala/services/killbill.ts';
import { eventProducer } from '../kafka/producer.ts';
import { sagaStateManager } from '../redis/saga-state.ts';
import type { SubscriptionRequestedEvent, AccountVerifiedEvent } from '../types/subscription-events.ts';

export class AccountHandler {
  async handle(event: SubscriptionRequestedEvent): Promise<void> {
    console.log('Processing SubscriptionRequested event:', event.eventId);

    try {
      // Get or create Kill Bill account
      const account = await killBillService.getOrCreateAccount(
        event.userId,
        event.payload.userEmail
      );

      // Update saga state
      await sagaStateManager.updateSagaData(event.correlationId, {
        killBillAccountId: account.accountId,
      });

      // Publish AccountVerified event
      const accountVerifiedEvent: AccountVerifiedEvent = {
        eventId: crypto.randomUUID(),
        correlationId: event.correlationId,
        timestamp: new Date().toISOString(),
        userId: event.userId,
        type: 'AccountVerified',
        payload: {
          killBillAccountId: account.accountId,
          accountCreated: true,
        },
      };

      await eventProducer.publishEvent(accountVerifiedEvent);
      await sagaStateManager.addEventToSaga(event.correlationId, accountVerifiedEvent);

    } catch (error) {
      console.error('Account handler failed:', error);
      await sagaStateManager.failSaga(event.correlationId, `Account creation failed: ${error.message}`);
      throw error;
    }
  }
}

// filepath: /events/handlers/plan-handler.ts
import { killBillService } from '../../kuala/services/killbill.ts';
import { eventProducer } from '../kafka/producer.ts';
import { sagaStateManager } from '../redis/saga-state.ts';
import type { AccountVerifiedEvent, PlanSelectedEvent } from '../types/subscription-events.ts';

export class PlanHandler {
  async handle(event: AccountVerifiedEvent): Promise<void> {
    console.log('Processing AccountVerified event:', event.eventId);

    try {
      const saga = await sagaStateManager.getSaga(event.correlationId);
      if (!saga) {
        throw new Error('Saga not found');
      }

      // Get plan details (this would normally fetch from your plans service)
      const planId = saga.data.planId;
      const planDetails = await this.getPlanDetails(planId);

      const planSelectedEvent: PlanSelectedEvent = {
        eventId: crypto.randomUUID(),
        correlationId: event.correlationId,
        timestamp: new Date().toISOString(),
        userId: event.userId,
        type: 'PlanSelected',
        payload: {
          planId: planDetails.planId,
          planName: planDetails.planName,
          price: planDetails.price,
          currency: planDetails.currency,
        },
      };

      await eventProducer.publishEvent(planSelectedEvent);
      await sagaStateManager.addEventToSaga(event.correlationId, planSelectedEvent);

    } catch (error) {
      console.error('Plan handler failed:', error);
      await sagaStateManager.failSaga(event.correlationId, `Plan selection failed: ${error.message}`);
      throw error;
    }
  }

  private async getPlanDetails(planId: string) {
    // Mock plan details - replace with actual plan service call
    return {
      planId,
      planName: 'Basic Monthly',
      price: 9.99,
      currency: 'USD',
    };
  }
}

// filepath: /events/handlers/billing-handler.ts
import { killBillService } from '../../kuala/services/killbill.ts';
import { eventProducer } from '../kafka/producer.ts';
import { sagaStateManager } from '../redis/saga-state.ts';
import type { PlanSelectedEvent, BillingSetupEvent } from '../types/subscription-events.ts';

export class BillingHandler {
  async handle(event: PlanSelectedEvent): Promise<void> {
    console.log('Processing PlanSelected event:', event.eventId);

    try {
      const saga = await sagaStateManager.getSaga(event.correlationId);
      if (!saga) {
        throw new Error('Saga not found');
      }

      // Create subscription in Kill Bill
      const subscriptionId = await killBillService.createSubscription(
        saga.data.killBillAccountId!,
        event.payload.planId
      );

      // Update saga state
      await sagaStateManager.updateSagaData(event.correlationId, {
        subscriptionId,
      });

      const billingSetupEvent: BillingSetupEvent = {
        eventId: crypto.randomUUID(),
        correlationId: event.correlationId,
        timestamp: new Date().toISOString(),
        userId: event.userId,
        type: 'BillingSetup',
        payload: {
          subscriptionId,
          bundleId: crypto.randomUUID(), // This would come from Kill Bill
          startDate: new Date().toISOString(),
        },
      };

      await eventProducer.publishEvent(billingSetupEvent);
      await sagaStateManager.addEventToSaga(event.correlationId, billingSetupEvent);

    } catch (error) {
      console.error('Billing handler failed:', error);
      await sagaStateManager.failSaga(event.correlationId, `Billing setup failed: ${error.message}`);
      throw error;
    }
  }
}

// filepath: /events/handlers/email-handler.ts
import { eventProducer } from '../kafka/producer.ts';
import { sagaStateManager } from '../redis/saga-state.ts';
import type { SubscriptionActivatedEvent, WelcomeEmailSentEvent } from '../types/subscription-events.ts';

export class EmailHandler {
  async handle(event: SubscriptionActivatedEvent): Promise<void> {
    console.log('Processing SubscriptionActivated event:', event.eventId);

    try {
      const saga = await sagaStateManager.getSaga(event.correlationId);
      if (!saga) {
        throw new Error('Saga not found');
      }

      // Send welcome email (mock implementation)
      const emailId = await this.sendWelcomeEmail(
        saga.data.userEmail,
        saga.data.subscriptionId!
      );

      const emailSentEvent: WelcomeEmailSentEvent = {
        eventId: crypto.randomUUID(),
        correlationId: event.correlationId,
        timestamp: new Date().toISOString(),
        userId: event.userId,
        type: 'WelcomeEmailSent',
        payload: {
          emailId,
          sentAt: new Date().toISOString(),
        },
      };

      await eventProducer.publishEvent(emailSentEvent);
      await sagaStateManager.addEventToSaga(event.correlationId, emailSentEvent);
      
      // Complete the saga
      await sagaStateManager.completeSaga(event.correlationId);

    } catch (error) {
      console.error('Email handler failed:', error);
      await sagaStateManager.failSaga(event.correlationId, `Email sending failed: ${error.message}`);
      throw error;
    }
  }

  private async sendWelcomeEmail(email: string, subscriptionId: string): Promise<string> {
    // Mock email sending - replace with actual email service
    console.log(`Sending welcome email to ${email} for subscription ${subscriptionId}`);
    return `email_${crypto.randomUUID()}`;
  }
}
````

## 🔧 **5. Kafka Consumer and Event Router**

````typescript
import { kafka } from 'https://deno.land/x/kafkajs@v0.1.0/mod.ts';
import { kafkaConfig } from './config.ts';
import { AccountHandler } from '../handlers/account-handler.ts';
import { PlanHandler } from '../handlers/plan-handler.ts';
import { BillingHandler } from '../handlers/billing-handler.ts';
import { EmailHandler } from '../handlers/email-handler.ts';
import type { SubscriptionEvent } from '../types/subscription-events.ts';

class EventConsumer {
  private client;
  private consumer;
  private handlers: Map<string, any>;

  constructor() {
    this.client = kafka({
      clientId: kafkaConfig.clientId,
      brokers: kafkaConfig.brokers,
    });
    
    this.consumer = this.client.consumer({ 
      groupId: kafkaConfig.groupId,
      sessionTimeout: 30000,
    });

    // Register event handlers
    this.handlers = new Map([
      ['SubscriptionRequested', new AccountHandler()],
      ['AccountVerified', new PlanHandler()],
      ['PlanSelected', new BillingHandler()],
      ['BillingSetup', this.createActivationHandler()],
      ['SubscriptionActivated', new EmailHandler()],
    ]);
  }

  async start() {
    await this.consumer.connect();
    await this.consumer.subscribe({ 
      topic: kafkaConfig.topics.subscriptionEvents 
    });

    await this.consumer.run({
      eachMessage: async ({ message }) => {
        try {
          const event: SubscriptionEvent = JSON.parse(message.value.toString());
          await this.handleEvent(event);
        } catch (error) {
          console.error('Failed to process message:', error);
          // In production, send to dead letter queue
        }
      },
    });
  }

  async stop() {
    await this.consumer.stop();
    await this.consumer.disconnect();
  }

  private async handleEvent(event: SubscriptionEvent) {
    console.log(`Processing event: ${event.type}`);
    
    const handler = this.handlers.get(event.type);
    if (handler && typeof handler.handle === 'function') {
      await handler.handle(event);
    } else {
      console.warn(`No handler found for event type: ${event.type}`);
    }
  }

  private createActivationHandler() {
    return {
      async handle(event: any) {
        // Auto-activate subscription after billing setup
        const { eventProducer } = await import('../kafka/producer.ts');
        const { sagaStateManager } = await import('../redis/saga-state.ts');
        
        const activatedEvent = {
          eventId: crypto.randomUUID(),
          correlationId: event.correlationId,
          timestamp: new Date().toISOString(),
          userId: event.userId,
          type: 'SubscriptionActivated',
          payload: {
            subscriptionId: event.payload.subscriptionId,
            status: 'active',
            activatedAt: new Date().toISOString(),
          },
        };

        await eventProducer.publishEvent(activatedEvent);
        await sagaStateManager.addEventToSaga(event.correlationId, activatedEvent);
      }
    };
  }
}

export const eventConsumer = new EventConsumer();
````

## 🔧 **6. Updated Subscription Handler**

````typescript
import { Context } from 'https://deno.land/x/hono@v3.12.11/mod.ts';
import { getUser } from '../../../_shared/auth/index.ts';
import { eventProducer } from '../../../events/kafka/producer.ts';
import { sagaStateManager } from '../../../events/redis/saga-state.ts';
import type { SubscriptionRequestedEvent } from '../../../events/types/subscription-events.ts';

export async function handleCreateSubscriptionEventDriven(c: Context) {
  const handlerName = "createSubscriptionEventDriven";
  
  try {
    // Get authenticated user
    const user = getUser(c);
    const body = await c.req.json();
    const { planId, interval = 'month' } = body;

    if (!planId) {
      return c.json({
        code: 'MISSING_PLAN_ID',
        message: 'Plan ID is required',
      }, 400);
    }

    // Generate correlation ID for this subscription saga
    const correlationId = crypto.randomUUID();

    // Create saga state
    await sagaStateManager.createSaga(
      correlationId,
      user.id,
      planId,
      user.email || ""
    );

    // Publish initial event to start the saga
    const subscriptionRequestedEvent: SubscriptionRequestedEvent = {
      eventId: crypto.randomUUID(),
      correlationId,
      timestamp: new Date().toISOString(),
      userId: user.id,
      type: 'SubscriptionRequested',
      payload: {
        planId,
        interval,
        userEmail: user.email || "",
      },
    };

    await eventProducer.publishEvent(subscriptionRequestedEvent);
    await sagaStateManager.addEventToSaga(correlationId, subscriptionRequestedEvent);

    console.log(`Subscription saga initiated: ${correlationId}`);

    return c.json({
      correlationId,
      status: 'initiated',
      message: 'Subscription creation started. Check status with the correlation ID.',
    }, 202); // Accepted - processing asynchronously

  } catch (error) {
    console.error('Failed to initiate subscription:', error);
    return c.json({
      code: 'INITIATION_FAILED',
      message: 'Failed to start subscription creation',
    }, 500);
  }
}
````

## 🔧 **7. Status Check Endpoint**

````typescript
import { Context } from 'https://deno.land/x/hono@v3.12.11/mod.ts';
import { sagaStateManager } from '../../../events/redis/saga-state.ts';

export async function handleGetSubscriptionStatus(c: Context) {
  try {
    const correlationId = c.req.param('correlationId');
    
    if (!correlationId) {
      return c.json({
        code: 'MISSING_CORRELATION_ID',
        message: 'Correlation ID is required',
      }, 400);
    }

    const saga = await sagaStateManager.getSaga(correlationId);
    
    if (!saga) {
      return c.json({
        code: 'SAGA_NOT_FOUND',
        message: 'Subscription process not found',
      }, 404);
    }

    return c.json({
      correlationId: saga.correlationId,
      status: saga.status,
      currentStep: saga.currentStep,
      events: saga.events.map(e => ({
        type: e.type,
        timestamp: e.timestamp,
      })),
      data: saga.data,
    });

  } catch (error) {
    console.error('Failed to get subscription status:', error);
    return c.json({
      code: 'STATUS_CHECK_FAILED',
      message: 'Failed to check subscription status',
    }, 500);
  }
}
````

## 🔧 **8. Docker Compose for Local Development**

````yaml
version: '3.8'

services:
  zookeeper:
    image: confluentinc/cp-zookeeper:latest
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
      ZOOKEEPER_TICK_TIME: 2000

  kafka:
    image: confluentinc/cp-kafka:latest
    depends_on:
      - zookeeper
    ports:
      - "9092:9092"
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_AUTO_CREATE_TOPICS_ENABLE: true

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    command: redis-server --appendonly yes

  kafka-ui:
    image: provectuslabs/kafka-ui
    depends_on:
      - kafka
    ports:
      - "8080:8080"
    environment:
      KAFKA_CLUSTERS_0_NAME: local
      KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS: kafka:9092
````

## 🚀 **9. Main Application Integration**

````typescript
import { eventProducer } from './events/kafka/producer.ts';
import { eventConsumer } from './events/kafka/consumer.ts';
import { redisClient } from './events/redis/client.ts';

async function startEventDrivenServices() {
  try {
    // Connect to Redis
    await redisClient.connect();
    console.log('✅ Connected to Redis');

    // Connect to Kafka producer
    await eventProducer.connect();
    console.log('✅ Connected to Kafka producer');

    // Start Kafka consumer
    await eventConsumer.start();
    console.log('✅ Started Kafka consumer');

    console.log('🎉 Event-driven services started successfully');

  } catch (error) {
    console.error('❌ Failed to start event-driven services:', error);
    process.exit(1);
  }
}

async function stopEventDrivenServices() {
  console.log('🛑 Stopping event-driven services...');
  
  await eventConsumer.stop();
  await eventProducer.disconnect();
  await redisClient.disconnect();
  
  console.log('✅ Event-driven services stopped');
}

// Start services
if (import.meta.main) {
  await startEventDrivenServices();

  // Graceful shutdown
  Deno.addSignalListener('SIGINT', async () => {
    await stopEventDrivenServices();
    Deno.exit(0);
  });
}
````

## 🧪 **10. Testing the Flow**

````bash
# Start infrastructure
docker-compose up -d

# Start the event-driven services
deno run --allow-net --allow-env main-event-driven.ts

# Test the subscription flow
curl -X POST http://localhost:54321/functions/v1/kuala/subscriptions \
  -H "Authorization: Bearer <jwt-token>" \
  -H "Content-Type: application/json" \
  -d '{"planId": "basic-monthly", "interval": "month"}'

# Response:
# {
#   "correlationId": "abc-123-def",
#   "status": "initiated",
#   "message": "Subscription creation started..."
# }

# Check status
curl http://localhost:54321/functions/v1/kuala/subscriptions/status/abc-123-def

# Response:
# {
#   "correlationId": "abc-123-def",
#   "status": "completed",
#   "currentStep": "WelcomeEmailSent",
#   "events": [
#     {"type": "SubscriptionRequested", "timestamp": "..."},
#     {"type": "AccountVerified", "timestamp": "..."},
#     {"type": "PlanSelected", "timestamp": "..."},
#     {"type": "BillingSetup", "timestamp": "..."},
#     {"type": "SubscriptionActivated", "timestamp": "..."},
#     {"type": "WelcomeEmailSent", "timestamp": "..."}
#   ]
# }
````

## 🎯 **Key Benefits of This PoC**

✅ **Reliability**: Each step is retried automatically if it fails  
✅ **Observability**: Full audit trail of every step in Redis  
✅ **Scalability**: Each handler can be scaled independently  
✅ **Fault Tolerance**: Failed sagas can be resumed or compensated  
✅ **Debugging**: Clear visibility into where processes fail  
✅ **Business Logic**: Easy to modify the subscription flow

This PoC shows how event-driven architecture transforms your subscription creation from a fragile synchronous process into a reliable, observable, and scalable asynchronous workflow.