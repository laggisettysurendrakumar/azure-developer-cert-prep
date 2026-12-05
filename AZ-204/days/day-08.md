# AZ-204 Day 8: Monitoring (Application Insights) & Caching (Redis)

## 1. Application Insights (APM & KQL)
- **Instrumentation / Connection String:** `APPLICATIONINSIGHTS_CONNECTION_STRING` (preferred over legacy InstrumentationKey).
- **Telemetry Types:** `RequestTelemetry`, `DependencyTelemetry` (SQL/HTTP), `ExceptionTelemetry`, `TraceTelemetry`, `MetricTelemetry` (`TrackMetric`).
- **Live Metrics:** ~1-second real-time stream during live production debugging.
- **Sampling:** Adaptive sampling (default in .NET) drops repetitive success telemetry under high load while keeping counts accurate.
- **KQL (Kusto Query Language) Basics:**
  ```kusto
  requests
  | where timestamp > ago(1h) and resultCode startswith "5"
  | summarize FailedCount = count() by name
  | order by FailedCount desc
  ```

## 2. Azure Cache for Redis (`StackExchange.Redis`)
### Cache-Aside Pattern in C#
```csharp
string? cached = await db.StringGetAsync(cacheKey);
if (cached is not null) return JsonSerializer.Deserialize<Order>(cached);

var order = await cosmosRepo.GetAsync(id); // Cache Miss -> read DB
await db.StringSetAsync(cacheKey, JsonSerializer.Serialize(order), TimeSpan.FromMinutes(10));
return order;
```
- **TTL (Time-To-Live):** Always set an expiration so stale data refreshes!
- **Eviction Policy:** `volatile-lru` (evicts least-recently-used keys *that have a TTL*).

## 3. Azure Front Door & CDN
- **Edge Caching & WAF** at Microsoft global PoPs.
- **Query String Caching Behavior:** *Ignore query strings*, *Bypass caching*, or *Cache every unique URL*.
