``` mermaid
sequenceDiagram
    participant C as Client
    participant K as Kuala API (Edge Function)
    participant R as RabbitMQ
    participant A as Account Service (Edge Function)
    participant S as Subscription Service (Edge Function)
    participant I as Invoice Service (Edge Function)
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

    Note over C,KB: GET SUBSCRIPTION FLOW
    C->>K: GET /subscriptions/{subscriptionId}<br/>{authToken}
        
    K->>KB: Get Subscription Details<br/>GET /1.0/kb/subscriptions/{subscriptionId}
    
    KB-->>K: Return subscription data<br/>{<br/>subscriptionId: string,<br/>bundleId: string,<br/>accountId: string,<br/>planName: string,<br/>productName: string,<br/>billingPeriod: string,<br/>chargedThroughDate: ISO8601,<br/>billingStartDate: ISO8601,<br/>billingEndDate: ISO8601,<br/>state: "ACTIVE"<br/>}
        
    K-->>C: 200 OK<br/>{<br/>subscription: {<br/>  id: string,<br/>  bundleId: string,<br/>  accountId: string,<br/>  userId: string,<br/>  planName: string,<br/>  productName: string,<br/>  billingPeriod: "MONTHLY",<br/>  state: "ACTIVE",<br/>  billingStartDate: ISO8601,<br/>  billingEndDate: ISO8601,<br/>  chargedThroughDate: ISO8601,<br/>  account: {<br/>    name: string,<br/>    email: string,<br/>    currency: string<br/>  }<br/>}<br/>}

    Note over K,I: All services deployed as Supabase Edge Functions
    Note over R: RabbitMQ handles all event messaging with full event schemas
    Note over DB: Supabase Database stores saga states and user-account mappings
    Note over KB: Kill Bill handles billing operations (accounts, subscriptions, invoices)
```