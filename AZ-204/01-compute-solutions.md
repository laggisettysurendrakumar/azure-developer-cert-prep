# AZ-204 Domain 1: Develop Azure Compute Solutions

## 1. Azure App Service (Managed Web Apps & APIs)
- **App Service Plan:** Defines the underlying compute (CPU, RAM, OS, Tier: *Free/Shared*, *Basic*, *Standard*, *Premium*). Multiple apps can share one Plan!
- **Deployment Slots (Standard+):** Deploy to a `staging` slot, warm it up, and **Swap** into `production` with **zero downtime**!
  - **Slot Settings:** Connection strings marked *Deployment slot setting* stick to the slot (don't swap!).
- **Scaling:**
  - *Scale Up (Vertical):* Bigger VM (B1 → P1v3).
  - *Scale Out (Horizontal):* More instances (1 → 10) based on CPU/HTTP queue rules.

## 2. Azure Functions (Serverless Event-Driven Code)
- **Hosting Plans:**
  - **Consumption / Flex Consumption:** Scales to zero, pay per execution (max timeout 5–10 mins).
  - **Premium (EP):** Pre-warmed instances (no cold starts!), VNet integration, unlimited timeout.
- **Triggers vs. Bindings:**
  - **Trigger (Exactly 1 per function):** *What starts the function* (`HttpTrigger`, `TimerTrigger`, `CosmosDBTrigger`, `ServiceBusTrigger`).
  - **Input / Output Bindings:** Declarative connections to read/write Blob, Queue, or Cosmos DB without boilerplate SDK code.
- **Durable Functions:** Stateful workflows in serverless (Function Chaining, Fan-out/Fan-in, Async HTTP APIs, Human Interaction).

## 3. Containers (ACR, ACI & Container Apps)
- **Azure Container Registry (ACR):** Private Docker image registry (`az acr build` builds images in the cloud without local Docker!).
- **Azure Container Instances (ACI):** Fastest way to run a single container without orchestrators.
- **Azure Container Apps (ACA):** Serverless Kubernetes-backed hosting with KEDA event-driven scaling (scales to 0!) and Dapr support.

---

## Hands-On Lab: Deploy an App Service + Staging Slot via `az` CLI
```bash
az group create -n rg-az204-lab -l eastus
az appservice plan create -n plan-az204 -g rg-az204-lab --sku S1 --is-linux
az webapp create -n my-az204-api-$RANDOM -g rg-az204-lab -p plan-az204 --runtime "DOTNETCORE:8.0"
az webapp deployment slot create -n my-az204-api -g rg-az204-lab --slot staging
```
*(Clean up afterward: `az group delete -n rg-az204-lab --yes --no-wait`)*
