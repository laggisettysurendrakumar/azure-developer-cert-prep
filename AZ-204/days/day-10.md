# AZ-204 Day 10: Messaging & Events + Full Exam Case-Study Review

## 1. Service Bus vs. Event Grid vs. Event Hubs (Final Mastery Table)
| Feature | Azure Service Bus | Azure Event Grid | Azure Event Hubs |
|---|---|---|---|
| **Type** | Enterprise Message Broker | Reactive Event Router | Big-Data Telemetry Stream |
| **Delivery** | Pull (Peek-Lock / Receive-Delete) | Push (Webhooks, Functions) | Pull (Partitioned Offset / Consumer Groups) |
| **Ordering** | **FIFO** via **Sessions** | No strict ordering | Ordered **per Partition** |
| **DLQ** | **Yes (Built-in Dead-Letter Queue)** | Yes (undelivered events to Blob) | No (use Capture to Blob/Data Lake) |
| **Pub/Sub** | **Topics & Subscriptions** (SQL/Correlation filters) | Event Subscriptions (subject/type filters) | Multiple **Consumer Groups** |

### Service Bus Receive Modes
- **`PeekLock` (Default & Safe):** Message is locked while processed; call `CompleteMessageAsync()` on success or `AbandonMessageAsync()` / `DeadLetterMessageAsync()` on failure.
- **`ReceiveAndDelete`:** Deletes immediately on read (faster, but risks data loss if consumer crashes!).

## 2. Final AZ-204 Exam Readiness Checklist
- [ ] Complete all 9 scenarios in [AZ-204 Practice Questions](../practice-questions.md).
- [ ] Run through [`CosmosDbConsoleDemo`](../Cosmos%20DB/CosmosDbConsoleDemo/) and [`Realtime-CosmosDb-example`](../Cosmos%20DB/Realtime-CosmosDb-example/).
- [ ] Take the free [Microsoft Learn AZ-204 Practice Assessment](https://learn.microsoft.com/en-us/credentials/certifications/azure-developer/) and aim for **80%+**.
- [ ] Review [Azure CLI Cheat Sheet](../../reference/azure-cli-cheatsheet.md) and [Certification Prep Guide](../../CERTIFICATION-PREP.md).
