# Frontend Subscription Integration Guide

This guide explains how to integrate the Kuala subscription system into your frontend application — covering authentication, plan listing, subscription creation (event-driven), status polling, and displaying active subscriptions.

## Overview

The subscription flow is **event-driven and asynchronous**:

```
User selects plan
    → POST /subscriptions/event-driven          (returns correlation_id immediately)
    → Poll GET /subscriptions/status/{id}       (saga: account → subscription → invoice)
    → GET /subscriptions                        (display active subscription)
```

---

## Base Configuration

```typescript
// config/api.ts
export const API_BASE_URL = "https://kuala-api-staging.seribasa.digital/functions/v1/kuala";
// or for local dev:
// export const API_BASE_URL = "http://localhost:54321/functions/v1/kuala";

export const SUPABASE_ANON_KEY = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."; // your anon key

// Helper to build authorized headers
export function authHeaders(accessToken: string): HeadersInit {
  return {
    "Content-Type": "application/json",
    "Authorization": `Bearer ${accessToken}`,
  };
}
```

---

## Step 1 — Authenticate the User

Authentication uses **Supabase OAuth with PKCE**. The user must be logged in before subscribing.

```typescript
// auth/login.ts

// 1a. Redirect to login (PKCE flow)
export function redirectToLogin(redirectTo: string) {
  const codeVerifier = generateCodeVerifier();          // random 64-char string
  const codeChallenge = await sha256Base64url(codeVerifier); // S256

  sessionStorage.setItem("pkce_verifier", codeVerifier);

  const params = new URLSearchParams({
    redirect_to: redirectTo,
    code_challenge: codeChallenge,
  });

  window.location.href = `${API_BASE_URL}/auth/authorize?${params}`;
}

// 1b. Exchange code for tokens (called in your OAuth callback page)
export async function exchangeCode(authCode: string): Promise<Session> {
  const codeVerifier = sessionStorage.getItem("pkce_verifier") ?? "";

  const res = await fetch(`${API_BASE_URL}/auth/exchange-token`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ auth_code: authCode, code_verifier: codeVerifier }),
  });

  if (!res.ok) throw new Error("Token exchange failed");
  return res.json(); // { access_token, refresh_token, expires_in, user, ... }
}

// 1c. Refresh access token
export async function refreshToken(refreshToken: string): Promise<Session> {
  const res = await fetch(`${API_BASE_URL}/auth/refresh-token`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ refresh_token: refreshToken }),
  });

  if (!res.ok) throw new Error("Token refresh failed");
  return res.json();
}
```

**Store tokens securely** — use `httpOnly` cookies or secure in-memory storage. Never `localStorage` in production.

---

## Step 2 — List Available Plans

Show the available plans on your pricing page. Plans come back as a flat array — filter/group by `billingPeriod` yourself.

```typescript
// subscriptions/plans.ts
export interface Plan {
  id: string;           // e.g. "basic-monthly", "premium-annual"
  name: string;         // e.g. "Basic"
  tier: "free" | "basic" | "premium" | "enterprise";
  features: string[];
  prices: Array<{ currency: "USD" | "IDR"; amount: number }>;
  selectable: boolean;  // false = enterprise (show "Contact Us" button instead)
  contactUs?: {
    email: string;
    subject: string;
    body: string;
  };
}

export async function getPlans(): Promise<Plan[]> {
  const res = await fetch(`${API_BASE_URL}/plans`);
  if (!res.ok) throw new Error("Failed to fetch plans");
  return res.json(); // returns Plan[]
}

// Usage in a React component:
// const plans = await getPlans();
// filter monthly:  plans.filter(p => p.id.endsWith("-monthly"))
// filter annually: plans.filter(p => p.id.endsWith("-annual"))
```

**Available plan IDs:**

| ID | Name | Billing | Selectable |
|----|------|---------|------------|
| `free-monthly` | Free | Monthly | ✅ |
| `basic-monthly` | Basic | Monthly | ✅ |
| `premium-monthly` | Premium | Monthly | ✅ |
| `enterprise-monthly` | Enterprise | Monthly | ❌ (Contact Us) |
| `free-annual` | Free | Annual | ✅ |
| `basic-annual` | Basic | Annual | ✅ |
| `premium-annual` | Premium | Annual | ✅ |
| `enterprise-annual` | Enterprise | Annual | ❌ (Contact Us) |

---

## Step 3 — Create a Subscription (Event-Driven)

This is the **recommended approach** — non-blocking, returns immediately with a `correlation_id`.

```typescript
// subscriptions/create.ts
export interface CreateSubscriptionResult {
  correlation_id: string;
  status: "processing";
  message: string;
}

export async function createSubscription(
  planId: string,
  accessToken: string,
): Promise<CreateSubscriptionResult> {
  const res = await fetch(`${API_BASE_URL}/subscriptions/event-driven`, {
    method: "POST",
    headers: authHeaders(accessToken),
    body: JSON.stringify({ planId }),
  });

  const data = await res.json();

  if (res.status === 409) {
    // Already has active subscription or a pending request
    if (data.code === "DUPLICATE_SUBSCRIPTION") {
      throw new Error("You already have an active subscription.");
    }
    if (data.code === "PENDING_SUBSCRIPTION_REQUEST") {
      // A prior saga is still running — return its correlation_id for polling
      return {
        correlation_id: data.correlation_id,
        status: "processing",
        message: data.message,
      };
    }
  }

  if (!res.ok) {
    throw new Error(data.message ?? "Subscription creation failed");
  }

  // HTTP 202 — accepted for async processing
  return data.data as CreateSubscriptionResult;
}
```

**Response shape (HTTP 202):**
```json
{
  "successful": true,
  "message": "Event-driven subscription request accepted",
  "data": {
    "correlation_id": "550e8400-e29b-41d4-a716-446655440000",
    "status": "processing",
    "message": "Subscription request is being processed"
  }
}
```

---

## Step 4 — Poll Subscription Status

After getting the `correlation_id`, poll the status endpoint until the saga completes or fails.

```typescript
// subscriptions/status.ts
export interface SubscriptionSagaStatus {
  correlation_id: string;
  status: "completed" | "failed" | "processing";
  current_state: "requested" | "account_ready" | "creating_subscription" |
                 "subscription_created" | "generating_invoice" | "completed" | "failed";
  message: string;
  progress: {
    totalSteps: number;
    completedSteps: number;
    percentage: number;  // 0–100
  };
  events: Array<{
    event_type: string;
    from_state: string | null;
    to_state: string;
    timestamp: string;
    triggered_by: string;
    reason: string;
  }>;
  data?: {
    accountId: string;
    subscriptionId: string;
    invoiceId: string;
  };
}

export async function getSubscriptionStatus(
  correlationId: string,
  accessToken: string,
): Promise<SubscriptionSagaStatus> {
  const res = await fetch(
    `${API_BASE_URL}/subscriptions/status/${correlationId}`,
    { headers: authHeaders(accessToken) },
  );

  if (res.status === 404) throw new Error("Subscription request not found.");
  if (!res.ok) throw new Error("Failed to fetch status");

  const body = await res.json();
  return body.data as SubscriptionSagaStatus;
}

/**
 * Poll until the saga reaches a terminal state (completed/failed).
 * Shows real-time progress to the user.
 */
export async function pollUntilComplete(
  correlationId: string,
  accessToken: string,
  options: {
    onProgress?: (status: SubscriptionSagaStatus) => void;
    intervalMs?: number;   // default: 2000ms
    timeoutMs?: number;    // default: 60000ms
  } = {},
): Promise<SubscriptionSagaStatus> {
  const { onProgress, intervalMs = 2000, timeoutMs = 60000 } = options;
  const deadline = Date.now() + timeoutMs;

  while (Date.now() < deadline) {
    const status = await getSubscriptionStatus(correlationId, accessToken);

    onProgress?.(status);

    if (status.current_state === "completed" || status.current_state === "failed") {
      return status;
    }

    await new Promise((r) => setTimeout(r, intervalMs));
  }

  throw new Error("Subscription timed out. Please check status manually.");
}
```

**Saga state progression:**

```
requested → account_ready → creating_subscription → subscription_created → generating_invoice → completed
                                                                                              ↘ failed
```

Each step maps to `progress.percentage`:
| State | % |
|-------|---|
| `requested` | 0% |
| `account_ready` | 25% |
| `creating_subscription` | 50% |
| `subscription_created` | 75% |
| `generating_invoice` | 90% |
| `completed` | 100% |

---

## Step 5 — Get Active Subscriptions

After the saga completes, fetch the user's active subscriptions to display billing info.

```typescript
// subscriptions/get.ts
export interface Subscription {
  id: string;
  bundleId: string;
  accountId: string;
  userId: string;
  planName: string;          // e.g. "basic-monthly"
  productName: string;       // e.g. "Basic"
  billingPeriod: "MONTHLY" | "ANNUAL";
  state: "ACTIVE" | "CANCELLED" | "BLOCKED" | "PENDING";
  billingStartDate: string;  // ISO 8601
  billingEndDate: string | null;
  chargedThroughDate: string; // next renewal date
  account: {
    name: string;
    email: string;
    currency: "USD" | "IDR";
  };
}

export async function getSubscriptions(accessToken: string): Promise<Subscription[]> {
  const res = await fetch(`${API_BASE_URL}/subscriptions`, {
    headers: authHeaders(accessToken),
  });

  if (res.status === 409) {
    // Pending request still running — prompt user to wait
    throw new Error("A subscription request is still being processed. Please wait.");
  }
  if (res.status === 502) {
    throw new Error("Billing service is temporarily unavailable. Please try again later.");
  }
  if (!res.ok) throw new Error("Failed to fetch subscriptions");

  const body = await res.json();
  return body.subscriptions as Subscription[];
}

// Check if user has an active subscription
export function getActiveSubscription(subscriptions: Subscription[]): Subscription | null {
  return subscriptions.find((s) => s.state === "ACTIVE") ?? null;
}
```

---

## Complete Integration Example (React)

```tsx
// pages/SubscribePage.tsx
import { useState } from "react";
import { getPlans, createSubscription, pollUntilComplete, getSubscriptions } from "./subscriptions";

export function SubscribePage({ accessToken }: { accessToken: string }) {
  const [status, setStatus] = useState<string>("");
  const [progress, setProgress] = useState<number>(0);
  const [loading, setLoading] = useState(false);

  const handleSubscribe = async (planId: string) => {
    setLoading(true);
    setStatus("Initiating subscription...");

    try {
      // Step 1: Create subscription (returns immediately)
      const { correlation_id } = await createSubscription(planId, accessToken);

      setStatus("Request accepted. Processing...");

      // Step 2: Poll for completion
      const result = await pollUntilComplete(correlation_id, accessToken, {
        intervalMs: 2000,
        timeoutMs: 60000,
        onProgress: (s) => {
          setProgress(s.progress.percentage);
          setStatus(`${s.message} (${s.progress.percentage}%)`);
        },
      });

      if (result.current_state === "completed") {
        setStatus("✅ Subscription created!");
        // Step 3: Fetch and display the active subscription
        const subs = await getSubscriptions(accessToken);
        const active = subs.find((s) => s.state === "ACTIVE");
        console.log("Active plan:", active?.planName);
      } else {
        setStatus("❌ Subscription failed. Please contact support.");
      }
    } catch (err) {
      setStatus(`Error: ${err instanceof Error ? err.message : String(err)}`);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div>
      <button disabled={loading} onClick={() => handleSubscribe("basic-monthly")}>
        Subscribe to Basic
      </button>
      {loading && (
        <div>
          <progress value={progress} max={100} />
          <p>{status}</p>
        </div>
      )}
    </div>
  );
}
```

---

## Error Handling Reference

| HTTP Code | `code` field | How to handle |
|-----------|-------------|---------------|
| `400` | `MISSING_PLAN_ID` | Show validation error |
| `400` | `INVALID_EVENT_STRUCTURE` | Show validation error |
| `401` | `UNAUTHORIZED` | Redirect to login / refresh token |
| `401` | `MISSING_AUTHORIZATION` | Include Bearer token in header |
| `409` | `DUPLICATE_SUBSCRIPTION` | Tell user they already have a plan |
| `409` | `PENDING_SUBSCRIPTION_REQUEST` | Reuse `data.correlation_id` from error and poll |
| `503` | `RABBITMQ_PUBLISH_ERROR` | Show "try again later" message |
| `500` | `UNKNOWN_ERROR` | Show generic error, log details |

**Handling 409 PENDING gracefully:**
```typescript
try {
  const result = await createSubscription(planId, accessToken);
  // ...poll result.correlation_id
} catch (err) {
  // If it's a pending request error, the API returns the existing correlation_id
  // so you can resume polling without creating a new request
}
```

---

## Token Refresh Strategy

Access tokens expire. Wrap all API calls with auto-refresh logic:

```typescript
// api/client.ts
export async function apiCall<T>(
  url: string,
  options: RequestInit,
  getToken: () => string,
  onTokenRefresh: (newToken: string) => void,
  storedRefreshToken: string,
): Promise<T> {
  let res = await fetch(url, {
    ...options,
    headers: { ...options.headers, Authorization: `Bearer ${getToken()}` },
  });

  // If 401, attempt token refresh once
  if (res.status === 401) {
    const session = await refreshToken(storedRefreshToken);
    onTokenRefresh(session.access_token);

    res = await fetch(url, {
      ...options,
      headers: { ...options.headers, Authorization: `Bearer ${session.access_token}` },
    });
  }

  if (!res.ok) {
    const body = await res.json().catch(() => ({}));
    throw new Error(body.message ?? `HTTP ${res.status}`);
  }

  return res.json();
}
```

---

## Environment Variables

```bash
# .env (frontend)
VITE_API_BASE_URL=https://kuala-api-staging.seribasa.digital/functions/v1/kuala
VITE_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

# Local development
VITE_API_BASE_URL=http://localhost:54321/functions/v1/kuala
```

---

## Quick Reference — API Endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `GET` | `/plans` | None | List all subscription plans |
| `POST` | `/subscriptions/event-driven` | ✅ Bearer | Initiate async subscription |
| `GET` | `/subscriptions/status/{correlationId}` | ✅ Bearer | Poll saga progress |
| `GET` | `/subscriptions` | ✅ Bearer | Get user's active subscriptions |
| `GET` | `/auth/authorize` | None | Start OAuth login |
| `POST` | `/auth/exchange-token` | None | Exchange auth code for tokens |
| `POST` | `/auth/refresh-token` | None | Refresh access token |
| `POST` | `/auth/logout` | ✅ Bearer | Log out user |
| `GET` | `/auth/me` | ✅ Bearer | Get current user profile |
