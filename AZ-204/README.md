# AZ-204: Developing Solutions for Microsoft Azure (Beginner → Expert)

**Prerequisites:** [AZ-900 Fundamentals](../AZ-900/README.md) (or basic cloud knowledge) + .NET / Node.js / Azure CLI basics.

## Official AZ-204 Exam Domains
1. **[Compute Solutions (25–30%)](./01-compute-solutions.md)** — App Service, Azure Functions, Containers (ACR, ACI, ACA)
2. **[Azure Storage & Cosmos DB (15–20%)](./02-azure-storage-and-cosmos-db.md)** — Blob Storage (SAS, Lifecycle, Leases) & Cosmos DB (Partition Keys, Consistency, Change Feed)
3. **[Azure Security (15–20%)](./03-azure-security.md)** — Entra ID (MSAL), Managed Identities, Key Vault
4. **[Monitor, Troubleshoot & Optimize (10–15%)](./04-monitoring-and-caching.md)** — Application Insights, Redis Cache-Aside, Front Door/CDN
5. **[Connect & Consume Services (20–25%)](./05-event-and-messaging.md)** — APIM, Event Grid, Event Hubs, Service Bus
6. **[AZ-204 Practice Questions & Scenarios](./practice-questions.md)**

## Existing .NET Code Projects in This Repo
- **[Cosmos DB Console Demo](./Cosmos%20DB/CosmosDbConsoleDemo/)** — CRUD basics with the .NET Cosmos DB SDK (`Program.cs`, `TodoItem.cs`)
- **[Real-Time Order & Inventory System](./Cosmos%20DB/Realtime-CosmosDb-example/)** — Production-style Web API (`Commerce.OrderApi`) + Azure Function Change Feed Processor (`Commerce.OrderProcessor`)
