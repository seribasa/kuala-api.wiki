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