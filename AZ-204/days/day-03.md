# AZ-204 Day 3: Containers (Docker, ACR, ACI & Azure Container Apps)

## 1. Azure Container Registry (ACR)
Private Docker registry in Azure (`Basic`, `Standard`, `Premium` with geo-replication).
- **`az acr build` (ACR Tasks):** Build a Docker image **in the cloud** from your `Dockerfile` without even installing Docker Desktop locally!
  ```bash
  az acr create -n myacr$RANDOM -g rg-dev --sku Basic
  az acr build --registry myacr --image order-api:v1 .
  ```

## 2. ACI vs. Azure Container Apps (ACA) vs. AKS
- **Azure Container Instances (ACI):** Fastest way to spin up a single isolated container (`az container create`)—great for short batch jobs or build agents. *(No built-in HTTP auto-scaling or ingress routing.)*
- **Azure Container Apps (ACA):** Built on Kubernetes + **KEDA** + **Envoy**:
  - Scales to **zero** when idle (HTTP, Queue, or Kafka length!).
  - Supports **Revisions & Traffic Splitting** (80% v1 / 20% v2 canary releases).
  - Built-in **Dapr** sidecars for microservice pub/sub and state.
- **AKS (Azure Kubernetes Service):** Full Kubernetes API control when you need custom operators/nodes.

## 3. Exam Check
**Q:** You need to run containerized microservices that scale to zero when idle and scale out automatically based on Azure Service Bus queue depth, without managing Kubernetes control planes. Which service?
<details><summary><strong>Answer</strong></summary><strong>Azure Container Apps (ACA)</strong> with KEDA Service Bus scaler.</details>
