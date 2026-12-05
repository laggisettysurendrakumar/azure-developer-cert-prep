# AZ-204 Domain 2: Azure Storage & Azure Cosmos DB

## 1. Azure Blob Storage (Developer Essentials)
- **Hierarchy:** `Storage Account` → `Container` → `Blob` (Block Blob for files/media, Append Blob for logs, Page Blob for VM disks).
- **Access Tiers:** `Hot` (frequent) → `Cool` (30+ days) → `Cold` (90+ days) → `Archive` (180+ days, offline—must **rehydrate** before reading!).
- **Lifecycle Management:** JSON rules that automatically move blobs from `Hot → Cool → Archive → Delete` after X days.
- **Blob Leases:** Exclusive lock (`15–60s` or `infinite`) preventing two writers from overwriting the same blob simultaneously.
- **Change Feed / Versioning / Soft Delete:** Protect against accidental overwrites and deletes.

---

## 2. Azure Cosmos DB (Master This—Heavily Tested!)

### Partition Keys (The #1 Design Decision)
Cosmos DB scales horizontally by splitting data into **Logical Partitions** (max **20 GB** per partition key value) mapped onto **Physical Partitions**.
- **Good Partition Key:** High cardinality (thousands of distinct values), evenly distributes writes & reads (e.g., `/customerId`, `/orderId`, `/tenantId`), and matches your most frequent `WHERE` queries!
- **Bad Partition Key:** `/country` or `/status` (`"Pending"`/`"Shipped"`)—creates **Hot Partitions** and hits the 20 GB limit!

### Request Units (RU/s) & Throughput
1 RU ≈ reading a **1 KB** item by `id` + `partitionKey`. Point reads (`ReadItemAsync(id, pk)`) cost ~1 RU; cross-partition queries (`SELECT * WHERE ...` without partition key) cost way more!

### The 5 Consistency Levels (Strongest → Fastest/Cheapest)
1. **Strong:** Linearizable—always reads the latest committed write (2x RU cost, highest latency).
2. **Bounded Staleness:** Reads lag by at most *K* versions or *T* seconds.
3. **Session (Default!):** Read-your-own-writes consistency within a user session—best balance for 90% of apps!
4. **Consistent Prefix:** Never sees out-of-order writes.
5. **Eventual:** Lowest latency/cost; replicas converge eventually.

### Change Feed
A persistent, ordered log of every insert/update in a container—ideal for triggering an **Azure Function (`CosmosDBTrigger`)** to update inventory or send notifications in real time!

---

## Explore Real .NET Cosmos DB Code Right in This Repo!
1. **Console CRUD Basics:** Open [`CosmosDbConsoleDemo/Program.cs`](./Cosmos%20DB/CosmosDbConsoleDemo/Program.cs) to see `CosmosClient`, `CreateDatabaseIfNotExistsAsync`, `CreateContainerIfNotExistsAsync`, and CRUD operations.
2. **Real-Time Order + Change Feed Architecture:** Open [`Realtime-CosmosDb-example/`](./Cosmos%20DB/Realtime-CosmosDb-example/) and inspect:
   - [`OrdersController.cs`](./Cosmos%20DB/Realtime-CosmosDb-example/Commerce.OrderApi/Controllers/OrdersController.cs)
   - [`OrderChangeFeedFunction.cs`](./Cosmos%20DB/Realtime-CosmosDb-example/Commerce.OrderProcessor/OrderChangeFeedFunction.cs) (live Azure Function reacting to Cosmos DB Change Feed!)
