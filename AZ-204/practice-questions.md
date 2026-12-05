# AZ-204 Practice Questions & Developer Scenarios

1. **You want to deploy an updated Web API to App Service with zero downtime and warm up the app before live traffic hits it. What should you use?**
   - A) Scale Out rules · B) Deployment Slots + Swap · C) Azure Front Door purge
   <details><summary><strong>Answer</strong></summary><strong>B) Deployment Slots + Swap</strong> (deploy to `staging`, warm up, then swap into `production`).</details>

2. **An Azure Function needs to run for 35 minutes per execution and connect to a private VNet SQL database. Which hosting plan is required?**
   - A) Consumption Plan · B) Premium Plan (EP) · C) Free App Service Plan
   <details><summary><strong>Answer</strong></summary><strong>B) Premium Plan (EP)</strong> (Consumption caps at 5–10 mins and lacks full VNet integration).</details>

3. **You are designing a Cosmos DB container for global e-commerce orders. Which Partition Key avoids Hot Partitions?**
   - A) `/orderStatus` · B) `/country` · C) `/customerId` (or `/orderId`)
   <details><summary><strong>Answer</strong></summary><strong>C) `/customerId` or `/orderId`</strong> (high cardinality, distributes writes evenly).</details>

4. **Which Cosmos DB consistency level is the default and guarantees "read-your-own-writes" within a user session?**
   - A) Strong · B) Session · C) Eventual
   <details><summary><strong>Answer</strong></summary><strong>B) Session</strong>.</details>

5. **You want an App Service to read secrets from Azure Key Vault without storing any Client ID or Client Secret in `appsettings.json`. What should you configure?**
   - A) SAS Token · B) Managed Identity + `DefaultAzureCredential` · C) Shared Key
   <details><summary><strong>Answer</strong></summary><strong>B) Managed Identity + `DefaultAzureCredential`</strong>.</details>

6. **Which type of Blob Storage SAS is signed using Microsoft Entra ID credentials instead of the Storage Account access key?**
   - A) Account SAS · B) Service SAS · C) User Delegation SAS
   <details><summary><strong>Answer</strong></summary><strong>C) User Delegation SAS</strong> (most secure SAS type).</details>

7. **In the Cache-Aside pattern with Azure Cache for Redis, what happens on a Cache Miss?**
   - A) Return HTTP 404 · B) Query the primary DB, store in Redis with a TTL, and return the data · C) Restart Redis
   <details><summary><strong>Answer</strong></summary><strong>B) Query the primary DB, store in Redis with a TTL, and return the data</strong>.</details>

8. **Which messaging service guarantees FIFO ordering (via Sessions) and provides a Dead-Letter Queue (DLQ) for failed order messages?**
   - A) Azure Event Grid · B) Azure Service Bus · C) Azure Event Hubs
   <details><summary><strong>Answer</strong></summary><strong>B) Azure Service Bus</strong>.</details>

9. **In Azure API Management (APIM), which policy section validates an incoming Entra ID JWT token before the request reaches your backend?**
   - A) `&lt;inbound&gt;` · B) `&lt;outbound&gt;` · C) `&lt;on-error&gt;`
   <details><summary><strong>Answer</strong></summary><strong>A) `&lt;inbound&gt;`</strong> (`&lt;validate-jwt&gt;`).</details>
