# AZ-204 Day 2: Azure Functions (Triggers, Bindings & Durable Functions)

## 1. Hosting Plans (Know Timeout & Scaling Limits!)
| Plan | Scales to Zero? | Max Timeout | VNet Integration? |
|---|---|---|---|
| **Consumption** | Yes (pay per run) | 5 min (max 10 min) | No |
| **Flex Consumption** | Yes (with always-ready option) | Configurable | Yes |
| **Premium (EP1–EP3)** | No (min 1 pre-warmed instance) | Unlimited (60 min HTTP) | Yes |
| **Dedicated (App Service Plan)** | No (Always On) | Unlimited | Yes |

## 2. Triggers & Bindings (.NET Isolated Worker Model)
- **Trigger:** Exactly **1** per function (`[HttpTrigger]`, `[TimerTrigger("0 */5 * * * *")]` 6-part CRON, `[CosmosDBTrigger]`, `[ServiceBusTrigger]`).
- **Input / Output Bindings:** Declaratively read or write Blob/Queue/Cosmos without writing SDK client setup!

## 3. Durable Functions (4 Key Patterns Tested on AZ-204!)
1. **Function Chaining:** `A → B → C` sequentially passing outputs.
2. **Fan-out / Fan-in:** Run 100 parallel child functions (`Task.WhenAll`), then aggregate results in 1 final function!
3. **Async HTTP APIs:** Return `202 Accepted` immediately with a `statusQueryGetUri` polling URL for long-running jobs.
4. **Monitor / Human Interaction:** Wait for an external approval event (`WaitForExternalEvent`) with a durable timer timeout.

> **Exam Rule:** Orchestrator functions MUST be **deterministic**—never call `DateTime.Now`, `Guid.NewGuid()`, or random I/O directly inside an Orchestrator (use `context.CurrentUtcDateTime` and `context.NewGuid()`!).
