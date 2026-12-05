# AZ-204 Day 5: Azure Cosmos DB Deep Dive & .NET SDK

## 1. Architecture: Account → Database → Container → Item
Every Item is a JSON document with a unique `id` + **Partition Key** (`pk`).
- **Logical Partition:** All items sharing the same Partition Key value (max **20 GB**).
- **Physical Partition:** Managed automatically by Azure; splits when data >50 GB or throughput >10,000 RU/s.

### Choosing a Partition Key (Heavily Tested!)
- **Write-Heavy Apps:** Pick high-cardinality keys that spread writes evenly (`/orderId`, `/deviceId`).
- **Read-Heavy Apps:** Pick the key used in your most frequent `WHERE` filter (`/customerId`, `/tenantId`) so queries hit **1 partition** instead of fanning out to all partitions!

## 2. RU/s Optimization & Consistency Levels
- **Point Read (`ReadItemAsync<T>(id, new PartitionKey(pk))`):** Cheapest (~1 RU for 1 KB)—always prefer over `SELECT * FROM c WHERE c.id = ...`!
- **5 Consistency Levels:** `Strong` (linearizable, 2x RUs) → `Bounded Staleness` → **`Session`** (default, read-your-own-writes) → `Consistent Prefix` → `Eventual`.

## 3. Hands-On Code Right in This Repo!
Open [`AZ-204/Cosmos DB/CosmosDbConsoleDemo/Program.cs`](../Cosmos%20DB/CosmosDbConsoleDemo/Program.cs) and trace:
1. `new CosmosClient(endpoint, key)`
2. `CreateDatabaseIfNotExistsAsync`
3. `CreateContainerIfNotExistsAsync` (notice the Partition Key path!)
4. `CreateItemAsync`, `ReadItemAsync`, and `GetItemQueryIterator`
