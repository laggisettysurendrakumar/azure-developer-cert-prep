# AZ-204 Domain 4: Monitor, Troubleshoot & Optimize Azure Solutions

## 1. Application Insights (Observability & Distributed Tracing)
Application Insights (backed by Log Analytics) tracks:
- **Requests, Dependencies (SQL/HTTP calls), Exceptions, Page Views, Custom Events/Metrics**.
- **Live Metrics:** Real-time CPU, memory, and request stream with ~1-second latency during incidents!
- **Application Map:** Visualizes microservices and spots slow database/API bottlenecks automatically.
- **Sampling (Adaptive vs. Fixed-Rate):** Reduces ingestion cost on high-traffic apps while keeping statistically accurate error/latency metrics.
- **Availability Tests:** Synthetic ping/multi-step tests checking endpoint uptime globally.

---

## 2. Azure Cache for Redis (Speeding Up Slow Databases)
### The Cache-Aside Pattern (Know Every Step!)
1. App checks **Redis** first (`cache.StringGetAsync(key)`).
2. **Cache Hit:** Return immediately (<1ms!).
3. **Cache Miss:** Query **Azure SQL / Cosmos DB**, store the result in Redis with a **TTL expiration** (`TimeSpan.FromMinutes(10)`), and return to the caller.

### Eviction Policies & Tiers
- Use **`volatile-lru`** (evicts least-recently-used keys *with an expiration*) or **`allkeys-lru`** when Redis memory fills up.
- Never cache sensitive PII without encryption/isolation, and always handle Redis outages gracefully (fall back to DB!).

---

## 3. Azure Front Door & CDN
- **Azure Front Door:** Global Layer-7 load balancer + WAF + SSL offloading + caching at Microsoft edge PoPs.
- **Cache Purging:** Force-clear stale assets after a release (`az afd endpoint purge ...`).
