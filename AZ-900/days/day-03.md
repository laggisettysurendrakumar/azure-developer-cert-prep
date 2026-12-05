# AZ-900 Day 3: Azure Architecture — Regions, Availability Zones & Resource Hierarchy

## 1. Physical Infrastructure
- **Azure Regions:** Geographic areas containing datacenters (e.g., *East US*, *West Europe*). Choose regions close to users for low latency and data-residency compliance.
- **Region Pairs:** Most regions are paired ~300+ miles apart within the same geography (e.g., *East US* ↔ *West US*) for sequential platform updates and geo-redundant storage replication.
- **Availability Zones (AZs):** **3+ physically separate datacenters** inside a single Region, each with independent power, cooling, and networking. Deploying across AZs protects against a single datacenter fire/power failure!

## 2. Logical Resource Hierarchy (4 Levels)
1. **Management Groups:** Top-level folders organizing multiple Subscriptions (apply Governance/Policy at scale).
2. **Subscriptions:** Billing and access boundary (Dev Subscription vs. Prod Subscription).
3. **Resource Groups (RGs):** Logical container holding all resources for one app (e.g., Web App + SQL + Storage). *Deleting an RG deletes everything inside it!*
4. **Resources:** Individual services (a VM, a Cosmos DB account).

## 3. Exam Check
**Q:** Can a single Resource Group contain resources from different Azure Regions?
<details><summary><strong>Answer</strong></summary><strong>Yes!</strong> A Resource Group's own metadata lives in one region, but resources inside it can be in different regions.</details>
