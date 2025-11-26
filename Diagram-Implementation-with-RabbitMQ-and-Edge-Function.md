``` mermaid
sequenceDiagram
    participant C as Client
    participant K as Kuala API (Edge Function)
    participant R as RabbitMQ
    participant A as Account Service (Edge Function)
    participant S as Subscription Service (Edge Function)
    participant I as Invoice Service (Edge Function)

    C->>K: POST /subscriptions<br/>{planId, authToken}
    
    K->>R: Publish SubscriptionRequested<br/>{<br/>eventId: uuid,<br/>correlationId: uuid,<br/>timestamp: ISO8601,<br/>userId: string,<br/>planId: string,<br/>email: string,<br/>name: string,<br/>metadata: {source: "api"}<br/>}
    
    K-->>C: 202 Accepted<br/>{subscription_id, correlation_id}

    R->>A: Consume SubscriptionRequested<br/>{<br/>eventId: uuid,<br/>correlationId: uuid,<br/>timestamp: ISO8601,<br/>userId: string,<br/>planId: string,<br/>email: string,<br/>name: string,<br/>metadata: {source: "api"}<br/>}
    
    A->>A: Create/Link Account<br/>Process user data
    
    A->>R: Publish AccountReady<br/>{<br/>eventId: uuid,<br/>correlationId: uuid,<br/>timestamp: ISO8601,<br/>userId: string,<br/>accountId: string,<br/>name: string,<br/>email: string,<br/>currency: string,<br/>planId: string,<br/>metadata: {<br/>  createdNew: boolean<br/>}<br/>}

    R->>S: Consume AccountReady<br/>{<br/>eventId: uuid,<br/>correlationId: uuid,<br/>timestamp: ISO8601,<br/>userId: string,<br/>accountId: string,<br/>name: string,<br/>email: string,<br/>currency: string,<br/>planId: string,<br/>metadata: {<br/>  createdNew: boolean<br/>}<br/>}
    
    S->>S: Create Subscription<br/>Setup billing cycle
    
    S->>R: Publish SubscriptionCreated<br/>{<br/>eventId: uuid,<br/>correlationId: uuid,<br/>timestamp: ISO8601,<br/>userId: string,<br/>accountId: string,<br/>subscriptionId: string,<br/>planId: string,<br/>metadata: {}<br/>}

    R->>I: Consume SubscriptionCreated<br/>{<br/>eventId: uuid,<br/>correlationId: uuid,<br/>timestamp: ISO8601,<br/>userId: string,<br/>accountId: string,<br/>subscriptionId: string,<br/>planId: string,<br/>metadata: {}<br/>}
    
    I->>I: Generate Invoice<br/>Calculate taxes & fees
    
    I->>R: Publish InvoiceGenerated<br/>{<br/>eventId: uuid,<br/>correlationId: uuid,<br/>timestamp: ISO8601,<br/>userId: string,<br/>accountId: string,<br/>subscriptionId: string,<br/>invoiceId: string,<br/>metadata: {}<br/>}

    Note over K,I: All services deployed as Supabase Edge Functions
    Note over R: RabbitMQ handles all event messaging with full event schemas
```