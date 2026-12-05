# AZ-204 Domain 5: Connect & Consume Azure & Third-Party Services

## 1. Messaging vs. Events (The #1 AZ-204 Architecture Decision)

| Service | Category | Purpose & When to Choose |
|---|---|---|
| **Azure Service Bus** | **Enterprise Messaging** | High-value commands/orders requiring **FIFO ordering (Sessions)**, **Dead-Letter Queues (DLQ)**, transactions, or **Topics/Subscriptions** (pub/sub with SQL filters). |
| **Azure Storage Queues** | **Simple Queueing** | Massive (>80 GB) simple task lists at ultra-low cost (no FIFO/DLQ/Topics). |
| **Azure Event Grid** | **Reactive Events** | Lightweight push notifications (*"Blob created"*, *"Resource deleted"*) using **CloudEvents** schema and webhook/Function subscribers. |
| **Azure Event Hubs** | **Big Data Streaming** | High-throughput telemetry ingestion (millions of IoT/clickstream events/sec) with **Consumer Groups** and **Partitioning**. |

---

## 2. Azure API Management (APIM)
APIM sits in front of your backend APIs (App Service, Azure Functions) as a unified gateway:
- **Products:** Bundle APIs (`Starter`, `Unlimited`) with Subscription Keys.
- **Policies (XML pipeline):**
  - `<inbound>`: Validate JWT (`<validate-jwt>`), rate-limit (`<rate-limit-by-key>`), rewrite URLs, check IP filters.
  - `<backend>`: Forward request to backend service.
  - `<outbound>`: Strip internal headers (`X-Powered-By`), transform XML → JSON, cache responses (`<cache-lookup>` / `<cache-store>`).
  - `<on-error>`: Return clean standardized error JSON.

---

## Quick Interactive Check
**Q:** You need to ingest 2 million IoT sensor readings per minute from factory devices. Which service do you pick: Service Bus, Event Grid, or Event Hubs?
<details>
<summary><strong>Click to reveal answer</strong></summary>

**Azure Event Hubs!** Event Hubs is built for massive, partitioned big-data telemetry streaming, whereas Service Bus is for enterprise transactional messaging and Event Grid is for discrete state-change notifications.

</details>
