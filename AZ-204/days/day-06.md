# AZ-204 Day 6: Cosmos DB Change Feed & Real-Time Architecture

## 1. What is the Change Feed?
The **Cosmos DB Change Feed** is a persistent, ordered log of every **insert and update** in a container (in exact modification order per partition key).
- **Important Exam Fact:** By default (Latest version mode), the Change Feed does **NOT** emit hard deletes! To react to deletes, use **Soft Delete** (`"isDeleted": true` + TTL) or **All versions and deletes** mode.

## 2. How to Consume the Change Feed
1. **Azure Functions (`[CosmosDBTrigger]`):** Easiest serverless way! Uses a **`leases` container** behind the scenes to track checkpoints across scaled worker instances.
2. **Change Feed Processor Library (.NET SDK):** When hosting your own background worker.

## 3. Stored Procedures, Triggers & UDFs (JavaScript in Cosmos DB)
- Written in **JavaScript**, registered per container, and execute **atomically inside a single Partition Key** (all-or-nothing transaction—roll back on `throw`).
- **TransactionalBatch (.NET SDK):** Preferred modern way to run multi-document ACID transactions within one Partition Key in C#!

## 4. Hands-On Code Right in This Repo!
Inspect the production-style Change Feed architecture in [`AZ-204/Cosmos DB/Realtime-CosmosDb-example/`](../Cosmos%20DB/Realtime-CosmosDb-example/):
- [`Commerce.OrderApi/Controllers/OrdersController.cs`](../Cosmos%20DB/Realtime-CosmosDb-example/Commerce.OrderApi/Controllers/OrdersController.cs) — Writes orders to Cosmos DB.
- [`Commerce.OrderProcessor/OrderChangeFeedFunction.cs`](../Cosmos%20DB/Realtime-CosmosDb-example/Commerce.OrderProcessor/OrderChangeFeedFunction.cs) — Listens to the Change Feed via `[CosmosDBTrigger]` and processes order events in real time!
