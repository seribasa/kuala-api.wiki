## **Phase 1: Infrastructure & Environment Setup - 10 days**
- Development Environment Setup - 3 days
- Database Schema Design - 2 days
- RabbitMQ Setup - 2 days
- Kill Bill Setup - 2 days
- Supabase Edge Functions Setup - 1 day

## **Phase 2: Shared Libraries & Utilities - 12 days**
- Error Handling Framework - 3 days
- State Management System - 4 days
- RabbitMQ Integration Library - 3 days
- Kill Bill Service Client - 2 days
- Domain Event Types - 1 day
- Compensation Framework - 2 days

## **Phase 3: Service Implementation - 14 days**
- Account Service Container - 5 days
- Subscription Service Container - 5 days
- Invoice Service Container - 4 days

## **Phase 4: API Edge Functions - 10 days**
- Create Subscription Endpoint - 4 days
- Subscription Status Endpoint - 3 days
- Get Subscription Endpoint - 3 days

## **Phase 5: Containerization & Deployment - 8 days**
- Docker Containerization - 3 days
- CI/CD Pipeline Setup - 3 days
- Infrastructure as Code - 2 days

## **Phase 6: Testing & Quality Assurance - 11 days**
- Unit Testing - 3 days
- Integration Testing - 4 days
- Load & Performance Testing - 2 days
- Security Testing - 2 days

## **Phase 7: Monitoring & Observability - 9 days**
- Logging Implementation - 2 days
- Metrics & Monitoring - 3 days
- Alerting Setup - 2 days
- Distributed Tracing - 2 days

## **Phase 8: Documentation & Handoff - 9 days**
- Technical Documentation - 3 days
- Operational Documentation - 2 days
- Developer Onboarding - 2 days
- Knowledge Transfer Sessions - 2 days

## **Phase 9: Production Launch - 5 days**
- Pre-launch Checklist - 2 days
- Gradual Rollout - 2 days
- Post-launch Monitoring - 1 day

---

## **Total Timeline**
**88 working days (~18 weeks / 4.5 months)**

With a team of 4-5 people working in parallel, this can be compressed to **8-10 weeks**.

---

## **Project Timeline: 8-10 Weeks**

---

## **Phase 1: Infrastructure & Environment Setup** (Week 1-2)

### **1.1 Development Environment Setup** (3 days)
Note: Implement API Gateway (KONG)

#### Subtasks:
- [x] Set up local development environment
  - Install Docker Desktop
  - Install Supabase CLI
  - Install RabbitMQ locally (via Docker)
  - Set up Kill Bill locally (via Docker Compose)
- [x] Configure environment variables
  - Create `.env.development`, `.env.staging`, `.env.production`
  - Document all required environment variables
- [x] Set up version control
  - Initialize Git repository structure
  - Create branch protection rules
  - Set up conventional commit standards

### **1.2 Database Schema Design** (2 days)

#### Subtasks:
- [x] Design saga state management tables
  ```sql
  -- state_transitions table
  -- subscription_states table
  -- event_log table
  -- processed_events table (for idempotency)
  -- user_account_mappings table
  ```
- [x] Create database migration files
- [x] Add indexes for performance
  - Index on `correlation_id`
  - Index on `user_id`
  - Index on `entity_id` + `entity_type`
- [x] Create stored procedures/functions
  - `get_entity_state_history()`
  - `transition_state()`
  - `get_current_state()`

### **1.3 RabbitMQ Setup** (2 days)

#### Subtasks:
- [x] Design exchange and queue topology
  ```
  Exchanges:
  - subscription-events (topic)
  - subscription-events-dlx (dead letter)
  
  Queues:
  - subscription-requested
  - account-ready
  - subscription-created
  - invoice-generated
  - subscription-dead-letter (DLQ)
  ```
- [x] Configure queue properties
  - Set TTL, max length, dead letter routing
we're not set TTL so Messages will stay in the queue until they are consumed and acknowledged (or rejected without requeue)
Queue max-length ( x-max-length ,  x-max-length-bytes ) (Current - ignore it)
Technically yes, you can ignore and not set them.
But for robustness it’s better to set them plus a dead-letter policy in systems where producers might flood the queue.
  - Enable message persistence
  - Configure consumer prefetch
- [x] Create RabbitMQ management scripts
  - Setup script for creating exchanges/queues
  - Cleanup/reset scripts for development
- [x] Test RabbitMQ connection and publishing

### **1.4 Kill Bill Setup** (2 days)

#### Subtasks:
- [x] Deploy Kill Bill instance (local/staging)
- [x] Create catalog XML with subscription plans
  ```xml
  <plan name="basic-monthly">
    <product>Basic</product>
    <finalPhase type="EVERGREEN">
      <duration>
        <unit>UNLIMITED</unit>
      </duration>
      <recurring>
        <billingPeriod>MONTHLY</billingPeriod>
        <recurringPrice>
          <price>
            <currency>USD</currency>
            <value>9.99</value>
          </price>
        </recurringPrice>
      </recurring>
    </finalPhase>
  </plan>
  ```
- [x] Upload catalog to Kill Bill
- [x] Test Kill Bill API endpoints
  - Account creation
  - Subscription creation
  - Invoice generation
- [x] Document Kill Bill API authentication

### **1.5 Supabase Edge Functions Setup** (1 day)

#### Subtasks:
- [x] Initialize Supabase project
- [x] Set up Edge Functions project structure
  ```
  supabase/functions/
  ├── _shared/
  │   ├── errors/
  │   ├── services/
  │   ├── types/
  │   └── rabbitmq.ts
  ├── create-subscription/
  ├── get-subscription/
  └── subscription-status/
  ```
- [x] Configure CORS and authentication
- [x] Set up function deployment pipeline

---

## **Phase 2: Shared Libraries & Utilities** (Week 2-3)

### **2.1 Error Handling Framework** (3 days)

#### Subtasks:
- [ ] Implement error classification system
  - Create `AppError` base class
  - Create `TransientError`, `PermanentError`, `PartialError` classes
  - Define error codes enum
- [ ] Build retry mechanism with exponential backoff
  ```typescript
  // _shared/errors/retry-utils.ts
  export async function withRetry<T>(
    operation: () => Promise<T>,
    config: RetryConfig
  ): Promise<T>
  ```
- [ ] Implement error classification logic
  - Pattern matching for transient errors
  - Pattern matching for permanent errors
- [ ] Add error logging utilities
  - Structured logging with correlation IDs
  - Error context capture

### **2.2 State Management System** (4 days)

#### Subtasks:
- [ ] Build `SubscriptionStateManager` class
  ```typescript
  class SubscriptionStateManager {
    async transitionToRequested()
    async transitionToAccountReady()
    async transitionToCreatingSubscription()
    async transitionToSubscriptionCreated()
    async transitionToGeneratingInvoice()
    async transitionToCompleted()
    async transitionToFailed()
    async getCurrentState()
    async getHistory()
    async hasPendingSubscriptionRequest()
  }
  ```
- [ ] Implement state transition validation
  - Check valid state transitions
  - Prevent invalid state changes
- [ ] Add state query methods
- [ ] Implement state history tracking
- [ ] Add concurrent state update handling (optimistic locking)

### **2.3 RabbitMQ Integration Library** (3 days)

#### Subtasks:
- [ ] Build RabbitMQ connection manager
  - Connection pooling
  - Automatic reconnection
  - Health checks
- [ ] Implement message publisher
  ```typescript
  async function publishEvent<T extends DomainEvent>(
    routingKey: string,
    event: T,
    options?: PublishOptions
  ): Promise<void>
  ```
- [ ] Build message consumer with retry logic
  ```typescript
  async function consumeWithRetry(
    queue: string,
    handler: MessageHandler,
    config: ConsumerConfig
  ): Promise<void>
  ```
- [ ] Add DLQ integration
  - Auto-route failed messages to DLQ
  - Add failure headers
- [ ] Implement circuit breaker pattern

### **2.4 Kill Bill Service Client** (2 days)

#### Subtasks:
- [ ] Build `KillBillService` class
  ```typescript
  class KillBillService {
    async getAccountByExternalKey(userId: string)
    async createAccount(data: AccountData)
    async getSubscriptions(accountId: string)
    async createSubscription(accountId: string, planId: string)
    async cancelSubscription(subscriptionId: string)
    async getInvoices(accountId: string)
    async createInvoice(accountId: string, targetDate: string)
    async voidInvoice(invoiceId: string)
  }
  ```
- [ ] Add request/response type definitions
- [ ] Implement authentication headers
- [ ] Add error handling for Kill Bill API errors
- [ ] Create mock service for testing

### **2.5 Domain Event Types** (1 day)

#### Subtasks:
- [ ] Define event interfaces
  ```typescript
  interface SubscriptionRequestedEvent extends DomainEvent {
    userId: string;
    planId: string;
    email: string;
    name: string;
  }
  
  interface AccountReadyEvent extends DomainEvent {
    userId: string;
    accountId: string;
    planId: string;
    name: string;
    email: string;
    currency: string;
  }
  // ... other events
  ```
- [ ] Create event validation schemas (Zod)
- [ ] Build event factory functions

### **2.6 Compensation Framework** (2 days)

#### Subtasks:
- [ ] Implement compensation actions
  ```typescript
  async function compensateSubscriptionCreated(
    subscriptionId: string,
    accountId: string
  ): Promise<CompensationResult>
  
  async function compensateInvoiceGenerated(
    invoiceId: string,
    subscriptionId: string
  ): Promise<CompensationResult>
  ```
- [ ] Build compensation orchestrator
- [ ] Add compensation logging
- [ ] Test compensation scenarios

---

## **Phase 3: Service Implementation** (Week 3-5)

### **3.1 Account Service Container** (5 days)

#### Subtasks:
- [ ] **Day 1-2: Core handler implementation**
  - Create `account-service` directory structure
  - Implement `handleSubscriptionRequested()` function
  - Add Kill Bill account check logic
  - Add Kill Bill account creation logic
  - Implement idempotency checks
  
- [ ] **Day 3: State management integration**
  - Integrate with `SubscriptionStateManager`
  - Add state transition to `account_ready`
  - Add error state transitions
  
- [ ] **Day 4: Event publishing**
  - Publish `AccountReady` event
  - Publish `AccountCreationFailed` event
  - Add event enrichment (metadata)
  
- [ ] **Day 5: Error handling**
  - Add retry logic for Kill Bill timeouts
  - Implement duplicate event detection
  - Add comprehensive error logging
  - Write unit tests

**File structure:**
```
account-service/
├── index.ts (main handler)
├── handlers/
│   └── subscription-requested.handler.ts
├── services/
│   └── account.service.ts
└── tests/
    └── account-service.test.ts
```

### **3.2 Subscription Service Container** (5 days)

#### Subtasks:
- [ ] **Day 1-2: Core handler implementation**
  - Create `subscription-service` directory structure
  - Implement `handleAccountReady()` function
  - Add Kill Bill subscription check logic
  - Add Kill Bill subscription creation logic
  - Handle existing subscription scenarios
  
- [ ] **Day 3: State management integration**
  - Integrate with `SubscriptionStateManager`
  - Add state transition to `subscription_created`
  - Handle failed account creation scenarios
  
- [ ] **Day 4: Event publishing**
  - Publish `SubscriptionCreated` event
  - Publish `SubscriptionCreationFailed` event
  - Publish `PaymentMethodRequired` event (if needed)
  
- [ ] **Day 5: Error handling & testing**
  - Add retry logic for transient failures
  - Implement compensation trigger for failures
  - Add idempotency checks
  - Write unit tests

**File structure:**
```
subscription-service/
├── index.ts
├── handlers/
│   └── account-ready.handler.ts
├── services/
│   └── subscription.service.ts
└── tests/
    └── subscription-service.test.ts
```

### **3.3 Invoice Service Container** (4 days)

#### Subtasks:
- [ ] **Day 1-2: Core handler implementation**
  - Create `invoice-service` directory structure
  - Implement `handleSubscriptionCreated()` function
  - Add Kill Bill invoice check logic
  - Add Kill Bill invoice generation logic
  - Handle existing invoice scenarios
  
- [ ] **Day 3: State management & compensation**
  - Integrate with `SubscriptionStateManager`
  - Add state transition to `completed`
  - Implement compensation trigger for failures
  - Add rollback logic (cancel subscription if invoice fails) # NO NEED (MANUAL VERIFY BY ADMIN)
  
- [ ] **Day 4: Event publishing & testing**
  - Publish `InvoiceGenerated` event
  - Publish `InvoiceGenerationFailed` event
  - Add comprehensive error handling
  - Write unit tests

**File structure:**
```
invoice-service/
├── index.ts
├── handlers/
│   └── subscription-created.handler.ts
├── services/
│   └── invoice.service.ts
└── tests/
    └── invoice-service.test.ts
```

---

## **Phase 4: API Edge Functions** (Week 5-6)

### **4.1 Create Subscription Endpoint** (4 days)

#### Subtasks:
- [ ] **Day 1: Core implementation**
  - Create `supabase/functions/create-subscription/index.ts`
  - Implement request validation (Zod schema)
  - Extract user from auth token
  - Validate plan exists
  
- [ ] **Day 2: Business logic**
  - Check for duplicate subscriptions
  - Check for pending subscription requests
  - Generate correlation ID and event ID
  - Create initial saga state
  
- [ ] **Day 3: Event publishing & response**
  - Publish `SubscriptionRequested` event to RabbitMQ
  - Handle RabbitMQ publish failures (fallback to DB)
  - Return 202 Accepted response
  - Add comprehensive error responses (400, 401, 409, 503)
  
- [ ] **Day 4: Testing**
  - Unit tests for validation
  - Integration tests with RabbitMQ
  - Test error scenarios
  - Load testing

**API Contract:**
```typescript
POST /subscriptions
Headers: Authorization: Bearer <token>
Body: {
  "planId": "basic-monthly"
}

Response 202:
{
  "subscription_id": "uuid",
  "correlation_id": "uuid",
  "status": "processing"
}
```

### **4.2 Subscription Status Endpoint** (3 days)

#### Subtasks:
- [ ] **Day 1: Core implementation**
  - Create `supabase/functions/subscription-status/index.ts`
  - Extract correlation ID from path params
  - Query saga state from database
  - Format response with progress percentage
  
- [ ] **Day 2: Response formatting**
  - Calculate progress (0-100%)
  - Include event history in response
  - Add human-readable status messages
  - Handle different saga states (in_progress, completed, failed, retrying)
  
- [ ] **Day 3: Testing & error handling**
  - Add 404 handling for non-existent saga
  - Add authorization checks (user can only see their own sagas)
  - Unit and integration tests
  - Test real-time status updates

# correlationId is one to one relation to userId

**API Contract:**
```typescript
GET /subscriptions/status/
Headers: Authorization: Bearer <token>

Response 200:
{
  "correlationId": "uuid",
  "status": "completed",
  "currentStep": "invoice_generated",
  "progress": {
    "totalSteps": 4,
    "completedSteps": 4,
    "percentage": 100
  },
  "events": [
    {"type": "SubscriptionRequested", "timestamp": "..."},
    {"type": "AccountReady", "timestamp": "..."},
    {"type": "SubscriptionCreated", "timestamp": "..."},
    {"type": "InvoiceGenerated", "timestamp": "..."}
  ],
  "data": {
    "accountId": "...",
    "subscriptionId": "...",
    "invoiceId": "..."
  }
}
```

### **4.3 Get Subscription Endpoint** (3 days)

#### Subtasks:
- [ ] **Day 1: Core implementation**
  - Create `supabase/functions/get-subscription/index.ts`
  - Extract user from auth token
  - Query user-account mappings from database
  - Checking the status of event is still not complete or not if yes adjust the response, can reuse Subscription Status Endpoint
  - Fetch subscriptions from Kill Bill for each account
  
- [ ] **Day 2: Response enrichment**
  - Aggregate subscriptions from multiple accounts
  - Enrich with account details (name, email, currency)
  - Add subscription status calculations
  - Handle pagination (if needed)
  
- [ ] **Day 3: Error handling & testing**
  - Handle Kill Bill timeout gracefully
  - Return partial results if some accounts fail
  - Add caching layer (optional)
  - Unit and integration tests

**API Contract:**
```typescript
GET /subscriptions
Headers: Authorization: Bearer <token>

Response 200:
{
  "subscriptions": [
    {
      "id": "subscription-id",
      "bundleId": "bundle-id",
      "accountId": "account-id",
      "userId": "user-id",
      "planName": "basic-monthly",
      "productName": "Basic",
      "billingPeriod": "MONTHLY",
      "state": "ACTIVE",
      "billingStartDate": "2024-01-01T00:00:00Z",
      "billingEndDate": null,
      "chargedThroughDate": "2024-02-01T00:00:00Z",
      "account": {
        "name": "John Doe",
        "email": "john@example.com",
        "currency": "USD"
      }
    }
  ],
  "some_failed": false
}
```

---

## **Phase 5: Containerization & Deployment** (Week 6-7)

### **5.1 Docker Containerization** (3 days)

#### Subtasks:
- [ ] **Account Service Container**
  - Create `Dockerfile` for account service
  - Add health check endpoint
  - Configure environment variables
  - Test container locally
  
- [ ] **Subscription Service Container**
  - Create `Dockerfile` for subscription service
  - Add health check endpoint
  - Configure environment variables
  - Test container locally
  
- [ ] **Invoice Service Container**
  - Create `Dockerfile` for invoice service
  - Add health check endpoint
  - Configure environment variables
  - Test container locally
  
- [ ] **Docker Compose for local development**
  ```yaml
  services:
    rabbitmq:
      image: rabbitmq:3-management
    killbill:
      image: killbill/killbill:latest
    postgres:
      image: postgres:15
    account-service:
      build: ./account-service
    subscription-service:
      build: ./subscription-service
    invoice-service:
      build: ./invoice-service
  ```

### **5.2 CI/CD Pipeline Setup** (3 days)

#### Subtasks:
- [ ] Set up GitHub Actions workflows
  - Workflow for running tests
  - Workflow for building Docker images
  - Workflow for deploying Edge Functions
  - Workflow for deploying containers
  
- [ ] Configure container registry
  - Push images to Docker Hub / GitHub Container Registry / ECR
  - Tag images with version and commit SHA
  
- [ ] Set up deployment environments
  - Development
  - Staging
  - Production
  
- [ ] Add deployment rollback strategy

**Example GitHub Action:**
```yaml
name: Deploy Services
on:
  push:
    branches: [main]

jobs:
  deploy-containers:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Build and push Docker images
        run: |
          docker build -t account-service:${{ github.sha }} ./account-service
          docker push account-service:${{ github.sha }}
      - name: Deploy to ECS/Kubernetes
        run: |
          # Deployment commands
```

### **5.3 Infrastructure as Code** (2 days)

#### Subtasks:
- [ ] Create Terraform/Pulumi scripts for:
  - RabbitMQ cluster (Amazon MQ / CloudAMQP)
  - Container orchestration (ECS / Kubernetes)
  - Load balancers
  - Database (Supabase already managed)
  
- [ ] Set up monitoring infrastructure
  - CloudWatch / Datadog
  - Log aggregation
  - Alerting rules
  
- [ ] Document infrastructure setup

---

## **Phase 6: Testing & Quality Assurance** (Week 7-8)

### **6.1 Unit Testing** (3 days)

#### Subtasks:
- [ ] Write unit tests for all services
  - Account service: 80%+ coverage
  - Subscription service: 80%+ coverage
  - Invoice service: 80%+ coverage
  - Shared libraries: 90%+ coverage
  
- [ ] Mock external dependencies
  - Kill Bill API mocks
  - RabbitMQ mocks
  - Database mocks
  
- [ ] Test edge cases
  - Null/undefined values
  - Invalid data
  - Boundary conditions

### **6.2 Integration Testing** (4 days)

#### Subtasks:
- [ ] **Day 1: Happy path testing**
  - Test complete subscription flow end-to-end
  - Verify all events are published and consumed
  - Verify saga state transitions
  - Verify Kill Bill operations
  
- [ ] **Day 2: Error scenario testing**
  - Test Kill Bill timeout handling
  - Test RabbitMQ connection failures
  - Test database connection failures
  - Verify retry mechanisms
  
- [ ] **Day 3: Idempotency testing**
  - Send duplicate events and verify single processing
  - Test duplicate API requests
  - Verify state consistency
  
- [ ] **Day 4: Compensation testing**
  - Test rollback when subscription creation fails
  - Test rollback when invoice generation fails
  - Verify compensation actions in Kill Bill

### **6.3 Load & Performance Testing** (2 days)

#### Subtasks:
- [ ] Set up load testing tools (k6, Gatling, or Artillery)
- [ ] Define performance benchmarks
  - API response time: < 200ms (for 202 response)
  - Saga completion time: < 5 seconds
  - Throughput: 100 requests/second
  
- [ ] Run load tests
  - Concurrent subscription requests
  - Sustained load testing (1 hour)
  - Spike testing
  
- [ ] Identify bottlenecks and optimize
  - Database query optimization
  - RabbitMQ consumer optimization
  - Connection pool sizing

### **6.4 Security Testing** (2 days)

#### Subtasks:
- [ ] Authentication & authorization testing
  - Test unauthorized access attempts
  - Test token validation
  - Test cross-user data access
  
- [ ] Input validation testing
  - SQL injection attempts
  - XSS attempts
  - Malformed JSON
  
- [ ] Secrets management audit
  - Ensure no hardcoded secrets
  - Verify environment variable usage
  - Check API key rotation

---

## **Phase 7: Monitoring & Observability** (Week 8-9)

### **7.1 Logging Implementation** (2 days)

#### Subtasks:
- [ ] Implement structured logging
  - Use JSON format
  - Include correlation IDs in all logs
  - Add log levels (DEBUG, INFO, WARN, ERROR)
  
- [ ] Set up log aggregation
  - Send logs to CloudWatch / Datadog / ELK
  - Create log parsing rules
  - Set up log retention policies
  
- [ ] Add log dashboards
  - Error rate by service
  - Request volume
  - Saga completion times

### **7.2 Metrics & Monitoring** (3 days)

#### Subtasks:
- [ ] Define key metrics
  ```
  - subscription_requests_total (counter)
  - subscription_requests_duration (histogram)
  - saga_state_transitions (counter)
  - rabbitmq_message_published (counter)
  - rabbitmq_message_consumed (counter)
  - killbill_api_calls (counter)
  - killbill_api_errors (counter)
  - dlq_message_count (gauge)
  ```
  
- [ ] Implement metrics collection
  - Add Prometheus exporters
  - Integrate with CloudWatch metrics
  
- [ ] Create monitoring dashboards
  - System health dashboard
  - Business metrics dashboard
  - SLA dashboard
  
- [ ] Set up health check endpoints
  ```typescript
  GET /health
  {
    "status": "healthy",
    "checks": {
      "database": "healthy",
      "rabbitmq": "healthy",
      "killbill": "healthy"
    }
  }
  ```

### **7.3 Alerting Setup** (2 days)

#### Subtasks:
- [ ] Define alerting rules
  - DLQ message count > 10 (critical)
  - Error rate > 5% (warning)
  - API latency > 1s (warning)
  - Kill Bill connection failure (critical)
  - Saga stuck in state > 5 minutes (warning)
  
- [ ] Set up alert channels
  - Email notifications
  - Slack/Discord webhooks
  - PagerDuty integration
  
- [ ] Create runbooks for common alerts
  - "High DLQ count" → Check error logs and retry failed messages
  - "Kill Bill down" → Check Kill Bill status and contact vendor
  - "Database connection failure" → Check connection pool and database health
  
- [ ] Test alert triggers

### **7.4 Distributed Tracing** (2 days)

#### Subtasks:
- [ ] Implement OpenTelemetry instrumentation
  - Trace HTTP requests
  - Trace RabbitMQ message flow
  - Trace Kill Bill API calls
  - Trace database queries
  
- [ ] Set up tracing backend (Jaeger / AWS X-Ray)
- [ ] Create trace dashboards
- [ ] Test end-to-end trace visibility

---

## **Phase 8: Documentation & Handoff** (Week 9-10)

### **8.1 Technical Documentation** (3 days)

#### Subtasks:
- [ ] **Architecture documentation**
  - System architecture diagram
  - Data flow diagrams
  - Sequence diagrams (already done!)
  - State machine diagrams
  
- [ ] **API documentation**
  - OpenAPI/Swagger specs for all endpoints
  - Example requests and responses
  - Error code reference
  - Authentication guide
  
- [ ] **Service documentation**
  - Account service README
  - Subscription service README
  - Invoice service README
  - Shared libraries documentation
  
- [ ] **Database documentation**
  - Schema diagrams
  - Table descriptions
  - Index rationale
  - Query examples

### **8.2 Operational Documentation** (2 days)

#### Subtasks:
- [ ] **Deployment guide**
  - Prerequisites
  - Step-by-step deployment instructions
  - Environment configuration
  - Rollback procedures
  
- [ ] **Troubleshooting guide**
  - Common issues and solutions
  - How to read logs
  - How to query saga state
  - How to reprocess DLQ messages
  
- [ ] **Monitoring playbook**
  - How to access dashboards
  - How to interpret metrics
  - How to respond to alerts
  
- [ ] **Disaster recovery plan**
  - Backup and restore procedures
  - Failover procedures
  - Data recovery processes

### **8.3 Developer Onboarding** (2 days)

#### Subtasks:
- [ ] Create developer setup guide
  - Local environment setup
  - How to run services locally
  - How to run tests
  - How to debug
  
- [ ] Record walkthrough videos (optional)
  - System overview (15 min)
  - Local development setup (10 min)
  - Debugging a failed saga (15 min)
  
- [ ] Create contributing guide
  - Code style guidelines
  - Pull request process
  - Testing requirements
  
- [ ] Add ADRs (Architecture Decision Records)
  - Why RabbitMQ over SQS?
  - Why saga pattern over distributed transactions?
  - Why Edge Functions vs traditional API?

### **8.4 Knowledge Transfer Sessions** (2 days)

#### Subtasks:
- [ ] **Session 1: Architecture overview**
  - Present system architecture
  - Walk through sequence diagrams
  - Explain event-driven patterns
  - Q&A
  
- [ ] **Session 2: Code walkthrough**
  - Walk through account service code
  - Explain error handling framework
  - Demonstrate local development
  - Q&A
  
- [ ] **Session 3: Operations**
  - Demonstrate monitoring dashboards
  - Walk through troubleshooting scenarios
  - Explain deployment process
  - Q&A
  
- [ ] Record all sessions for future reference

---

## **Phase 9: Production Launch** (Week 10)

### **9.1 Pre-launch Checklist** (2 days)

#### Subtasks:
- [ ] Security audit
  - Review all authentication mechanisms
  - Review CORS configuration
  - Review API rate limiting
  - Review secrets management
  
- [ ] Performance validation
  - Run load tests against staging
  - Verify autoscaling works
  - Verify database connection pooling
  
- [ ] Data validation
  - Verify Kill Bill catalog is correct
  - Verify all plans are configured
  - Test with real credit cards (in Kill Bill test mode)
  
- [ ] Monitoring validation
  - Verify all metrics are reporting
  - Verify all alerts are configured
  - Test alert delivery
  
- [ ] Backup validation
  - Verify automated backups are running
  - Test restore procedure
  
- [ ] Communication plan
  - Prepare stakeholder communications
  - Prepare user communications (if applicable)

### **9.2 Gradual Rollout** (2 days)

#### Subtasks:
- [ ] **Phase 1: Internal testing (5% traffic)**
  - Enable for internal users only
  - Monitor for 24 hours
  - Fix any critical issues
  
- [ ] **Phase 2: Beta users (20% traffic)**
  - Enable for selected beta users
  - Monitor for 48 hours
  - Gather feedback
  
- [ ] **Phase 3: General availability (100% traffic)**
  - Enable for all users
  - Monitor closely for 1 week
  - Be ready to rollback if needed

### **9.3 Post-launch Monitoring** (1 week)

#### Subtasks:
- [ ] Monitor key metrics daily
  - Success rate
  - Error rate
  - Latency
  - DLQ size
  
- [ ] Review logs for anomalies
- [ ] Analyze user feedback
- [ ] Create prioritized backlog for improvements

---

## **Ongoing Maintenance Tasks**

After launch, maintain these ongoing tasks:

### Weekly:
- [ ] Review DLQ and reprocess/analyze failed messages
- [ ] Review error logs and identify patterns
- [ ] Check monitoring dashboards for trends
- [ ] Review and update documentation

### Monthly:
- [ ] Review and optimize database indexes
- [ ] Review and update API documentation
- [ ] Security patch updates
- [ ] Performance optimization review

### Quarterly:
- [ ] Disaster recovery drill
- [ ] Load testing with updated traffic patterns
- [ ] Security audit
- [ ] Architecture review

---

## **Dependencies & Critical Path**

### Critical Path:
```
Phase 1 (Infrastructure) 
  ↓
Phase 2 (Shared Libraries) 
  ↓
Phase 3 (Service Implementation) 
  ↓
Phase 4 (API Functions) 
  ↓
Phase 5 (Deployment) 
  ↓
Phase 6 (Testing) 
  ↓
Phase 7 (Monitoring) 
  ↓
Phase 8 (Documentation) 
  ↓
Phase 9 (Launch)
```

### Parallel Tracks (can be done simultaneously):
- **Track 1**: Account Service + Subscription Service + Invoice Service (after Phase 2)
- **Track 2**: API Functions (after Phase 2)
- **Track 3**: Monitoring setup (can start after Phase 3)
- **Track 4**: Documentation (can start after Phase 3)

---

## **Team Recommendations**

For optimal execution:

- **Backend Developer 1**: Account Service + Subscription Service
- **Backend Developer 2**: Invoice Service + Shared Libraries
- **Full-stack Developer**: API Edge Functions + Frontend integration
- **DevOps Engineer**: Infrastructure, CI/CD, Monitoring
- **QA Engineer**: Testing (all phases)

**Total estimated effort**: 8-10 weeks with a team of 4-5 people

---

## **Risk Mitigation**

| Risk | Mitigation |
|------|------------|
| Kill Bill learning curve | Allocate extra time in Phase 1 for Kill Bill exploration |
| RabbitMQ complexity | Use managed service (CloudAMQP) to reduce operational burden |
| Edge Function cold starts | Use provisioned concurrency or keep-alive pings |
| Saga state inconsistency | Implement comprehensive testing in Phase 6 |
| Production incidents | Have rollback plan ready, implement gradual rollout |

---
